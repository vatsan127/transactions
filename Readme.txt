================================================================================
                   SPRING TRANSACTION MANAGEMENT — NOTES
================================================================================

================================================================================
1. WHAT IS A TRANSACTION?
================================================================================

A transaction is a unit of work that is either fully completed or fully rolled
back. It follows the ACID properties:

  A - Atomicity    : All operations succeed or none do.
  C - Consistency  : Data moves from one valid state to another.
  I - Isolation    : Concurrent transactions don't interfere with each other.
  D - Durability   : Once committed, data survives crashes.

Example: Transferring $100 from Account A to Account B.
  - Debit $100 from A
  - Credit $100 to B
  If the credit fails, the debit must also be rolled back.

Spring provides two ways to manage transactions:
  - Declarative  : Using @Transactional annotation (most common)
  - Programmatic : Using TransactionTemplate or PlatformTransactionManager


================================================================================
2. @TRANSACTIONAL BASICS
================================================================================

Add @Transactional to a service method to wrap it in a transaction.

  @Service
  public class AccountService {

      @Transactional
      public void transfer(Long fromId, Long toId, BigDecimal amount) {
          Account from = accountRepository.findById(fromId).orElseThrow();
          Account to = accountRepository.findById(toId).orElseThrow();

          from.setBalance(from.getBalance().subtract(amount));
          to.setBalance(to.getBalance().add(amount));

          accountRepository.save(from);
          accountRepository.save(to);
      }
  }

How it works under the hood:
  1. Spring creates a proxy around the bean.
  2. When transfer() is called, the proxy intercepts the call.
  3. It begins a transaction before the method executes.
  4. If the method completes normally -> COMMIT.
  5. If the method throws an unchecked exception -> ROLLBACK.

Where to place @Transactional:
  - On a method    : Applies to that method only.
  - On a class     : Applies to ALL public methods of the class.
  - Method-level overrides class-level settings.

Important: @Transactional only works on PUBLIC methods called from OUTSIDE
the class (due to proxy-based AOP). See Section 8 for the pitfall.


================================================================================
3. ROLLBACK BEHAVIOR
================================================================================

DEFAULT RULES:
  - RuntimeException (unchecked) and Error  -> ROLLBACK
  - Checked exceptions (Exception subclass) -> NO ROLLBACK (commits!)

This is the #1 surprise for beginners.

  @Transactional
  public void process() throws IOException {
      // ... do database work ...
      throw new IOException("file not found");
      // Transaction COMMITS! IOException is a checked exception.
  }

CUSTOMIZING ROLLBACK:

  // Rollback for a specific checked exception
  @Transactional(rollbackFor = IOException.class)

  // Rollback for all exceptions
  @Transactional(rollbackFor = Exception.class)

  // Do NOT rollback for a specific unchecked exception
  @Transactional(noRollbackFor = IllegalArgumentException.class)

  // Combine both
  @Transactional(
      rollbackFor = Exception.class,
      noRollbackFor = EntityNotFoundException.class
  )

BEST PRACTICE:
  Use @Transactional(rollbackFor = Exception.class) if you want safe behavior
  for all exceptions. Many teams adopt this as a default convention.


================================================================================
4. PROPAGATION TYPES
================================================================================

Propagation defines what happens when a transactional method calls another
transactional method. Set via @Transactional(propagation = Propagation.XXX).

There are 7 propagation types:

  ┌──────────────────┬───────────────────────────────────────────────────────┐
  │ Propagation      │ Behavior                                            │
  ├──────────────────┼───────────────────────────────────────────────────────┤
  │ REQUIRED         │ Join existing txn, or create new one if none exists. │
  │ (DEFAULT)        │ Most common. Use this unless you have a reason not   │
  │                  │ to.                                                  │
  ├──────────────────┼───────────────────────────────────────────────────────┤
  │ REQUIRES_NEW     │ Always create a NEW transaction. Suspend the         │
  │                  │ existing one if present. The new txn commits/rolls   │
  │                  │ back independently.                                  │
  │                  │                                                      │
  │                  │ Use case: Audit logging that must persist even if    │
  │                  │ the outer transaction rolls back.                    │
  ├──────────────────┼───────────────────────────────────────────────────────┤
  │ NESTED           │ Create a savepoint within the existing txn. If the   │
  │                  │ nested part fails, only roll back to the savepoint,  │
  │                  │ not the entire outer transaction.                    │
  │                  │                                                      │
  │                  │ Note: Not all databases/JPA providers support this.  │
  │                  │ Works with JDBC but not always with JPA/Hibernate.   │
  ├──────────────────┼───────────────────────────────────────────────────────┤
  │ MANDATORY        │ Must run within an existing transaction. Throws      │
  │                  │ exception if no transaction exists.                  │
  │                  │                                                      │
  │                  │ Use case: Repository methods that should never be    │
  │                  │ called without a transaction.                        │
  ├──────────────────┼───────────────────────────────────────────────────────┤
  │ SUPPORTS         │ Run within a transaction if one exists, otherwise    │
  │                  │ run without one. Doesn't enforce anything.           │
  ├──────────────────┼───────────────────────────────────────────────────────┤
  │ NOT_SUPPORTED    │ Always run WITHOUT a transaction. Suspend existing   │
  │                  │ transaction if one exists.                           │
  │                  │                                                      │
  │                  │ Use case: Long-running read operations that should   │
  │                  │ not hold a transaction open.                         │
  ├──────────────────┼───────────────────────────────────────────────────────┤
  │ NEVER            │ Must NOT run within a transaction. Throws exception  │
  │                  │ if a transaction exists.                             │
  └──────────────────┴───────────────────────────────────────────────────────┘

EXAMPLE — REQUIRES_NEW for audit logging:

  @Service
  public class TransferService {

      @Transactional
      public void transfer(Long fromId, Long toId, BigDecimal amount) {
          // ... debit and credit logic ...
          auditService.log("Transfer of " + amount);  // separate txn
      }
  }

  @Service
  public class AuditService {

      @Transactional(propagation = Propagation.REQUIRES_NEW)
      public void log(String message) {
          auditRepository.save(new AuditLog(message));
          // This commits even if transfer() rolls back.
      }
  }

VISUAL — REQUIRED vs REQUIRES_NEW:

  REQUIRED (default):
    Outer txn ──────────────────────────────────────────> commit/rollback
                  ↑ inner joins outer ↑
                  │                   │
                  └───── inner() ─────┘

  REQUIRES_NEW:
    Outer txn ─────── suspended ──────── resumed ──────> commit/rollback
                         ↑                  ↑
                         │   New txn ───────│──> commit/rollback
                         │                  │
                         └── inner() ───────┘


================================================================================
5. ISOLATION LEVELS
================================================================================

Isolation controls how much one transaction can "see" of another's uncommitted
work. Set via @Transactional(isolation = Isolation.XXX).

  ┌──────────────────────┬────────────────────────────────────────────────────┐
  │ Isolation Level      │ Description                                      │
  ├──────────────────────┼────────────────────────────────────────────────────┤
  │ DEFAULT              │ Use the database's default (usually               │
  │                      │ READ_COMMITTED for PostgreSQL).                   │
  ├──────────────────────┼────────────────────────────────────────────────────┤
  │ READ_UNCOMMITTED     │ Can see uncommitted changes from other txns       │
  │                      │ (dirty reads). Rarely used.                       │
  ├──────────────────────┼────────────────────────────────────────────────────┤
  │ READ_COMMITTED       │ Can only see committed data. Prevents dirty       │
  │                      │ reads. PostgreSQL default.                        │
  ├──────────────────────┼────────────────────────────────────────────────────┤
  │ REPEATABLE_READ      │ Same query in the same txn returns the same       │
  │                      │ results. Prevents dirty + non-repeatable reads.   │
  ├──────────────────────┼────────────────────────────────────────────────────┤
  │ SERIALIZABLE         │ Strongest. Transactions execute as if serial.     │
  │                      │ Prevents all anomalies but slowest performance.   │
  └──────────────────────┴────────────────────────────────────────────────────┘

READ ANOMALIES EXPLAINED:

  Dirty Read:
    Txn A writes data but hasn't committed.
    Txn B reads that uncommitted data.
    Txn A rolls back.
    Txn B now has data that never existed. -> BAD

  Non-Repeatable Read:
    Txn A reads a row.
    Txn B updates that row and commits.
    Txn A reads the same row again -> gets different data. -> SURPRISING

  Phantom Read:
    Txn A queries "SELECT * FROM accounts WHERE balance > 1000" -> 5 rows.
    Txn B inserts a new account with balance 2000 and commits.
    Txn A runs the same query again -> 6 rows. -> PHANTOM ROW

  ┌──────────────────────┬────────────┬──────────────────┬──────────────┐
  │ Isolation Level      │ Dirty Read │ Non-Repeatable   │ Phantom Read │
  ├──────────────────────┼────────────┼──────────────────┼──────────────┤
  │ READ_UNCOMMITTED     │ Possible   │ Possible         │ Possible     │
  │ READ_COMMITTED       │ Prevented  │ Possible         │ Possible     │
  │ REPEATABLE_READ      │ Prevented  │ Prevented        │ Possible     │
  │ SERIALIZABLE         │ Prevented  │ Prevented        │ Prevented    │
  └──────────────────────┴────────────┴──────────────────┴──────────────┘

EXAMPLE:

  @Transactional(isolation = Isolation.REPEATABLE_READ)
  public void generateReport() {
      // Multiple reads within this method will see consistent data,
      // even if other transactions commit changes in between.
      BigDecimal total1 = accountRepository.sumAllBalances();
      // ... some processing ...
      BigDecimal total2 = accountRepository.sumAllBalances();
      // total1 and total2 will be the same.
  }


================================================================================
6. READ-ONLY TRANSACTIONS
================================================================================

Mark a transaction as read-only when it only reads data:

  @Transactional(readOnly = true)
  public List<Account> getAllAccounts() {
      return accountRepository.findAll();
  }

What readOnly = true does:
  - Hints to the database driver and Hibernate to optimize for reads.
  - Hibernate skips dirty checking (doesn't compare entity snapshots).
  - Some databases (like PostgreSQL) can optimize query execution.
  - If you accidentally try to write, Hibernate will throw an exception.

When to use:
  - Any query-only service method.
  - Report generation.
  - Dashboard data loading.

Class-level pattern:

  @Service
  @Transactional(readOnly = true)   // default for all methods
  public class AccountService {

      public List<Account> getAll() { ... }      // read-only

      public Account getById(Long id) { ... }    // read-only

      @Transactional                              // overrides: read-write
      public void transfer(...) { ... }
  }


================================================================================
7. PROGRAMMATIC TRANSACTIONS
================================================================================

Sometimes you need finer control than @Transactional provides.

OPTION A — TransactionTemplate (recommended for programmatic use):

  @Service
  public class AccountService {

      private final TransactionTemplate transactionTemplate;

      public AccountService(PlatformTransactionManager txManager) {
          this.transactionTemplate = new TransactionTemplate(txManager);
      }

      public void transfer(Long fromId, Long toId, BigDecimal amount) {
          transactionTemplate.execute(status -> {
              Account from = accountRepository.findById(fromId).orElseThrow();
              Account to = accountRepository.findById(toId).orElseThrow();

              from.setBalance(from.getBalance().subtract(amount));
              to.setBalance(to.getBalance().add(amount));

              accountRepository.save(from);
              accountRepository.save(to);
              return null;
          });
      }
  }

  You can also manually trigger rollback:

      transactionTemplate.execute(status -> {
          // ... do work ...
          if (someCondition) {
              status.setRollbackOnly();  // force rollback
          }
          return null;
      });

OPTION B — PlatformTransactionManager directly (low-level):

  @Service
  public class AccountService {

      private final PlatformTransactionManager txManager;

      public void transfer(...) {
          DefaultTransactionDefinition def = new DefaultTransactionDefinition();
          def.setPropagationBehavior(TransactionDefinition.PROPAGATION_REQUIRED);

          TransactionStatus status = txManager.getTransaction(def);
          try {
              // ... do work ...
              txManager.commit(status);
          } catch (Exception ex) {
              txManager.rollback(status);
              throw ex;
          }
      }
  }

When to use programmatic transactions:
  - When only part of a method needs to be transactional.
  - When you need conditional transaction logic.
  - When working with multiple data sources.
  - When @Transactional's proxy limitation is a problem (see Section 8).


================================================================================
8. SELF-INVOCATION PITFALL
================================================================================

This is the most common mistake with Spring transactions.

THE PROBLEM:
  @Transactional works via Spring AOP proxies. When you call a method within
  the same class, the call bypasses the proxy, so @Transactional has NO EFFECT.

  @Service
  public class AccountService {

      public void processAll() {
          for (Account a : accountRepository.findAll()) {
              updateAccount(a);  // DIRECT CALL — bypasses proxy!
          }
      }

      @Transactional
      public void updateAccount(Account a) {
          // This is NOT running in a transaction when called from processAll()
          // because the call doesn't go through the proxy.
          a.setBalance(a.getBalance().add(BigDecimal.TEN));
          accountRepository.save(a);
      }
  }

WHY IT HAPPENS:

  External call (works):
    Caller  -->  [Proxy: begin txn]  -->  AccountService.updateAccount()
                                          [Proxy: commit/rollback]

  Self-invocation (broken):
    AccountService.processAll()  -->  this.updateAccount()
                                      ↑ direct call, no proxy involved

SOLUTIONS:

  1. Move the method to a separate service (simplest and recommended):

     @Service
     public class AccountProcessor {
         @Transactional
         public void updateAccount(Account a) { ... }
     }

     @Service
     public class AccountService {
         private final AccountProcessor processor;

         public void processAll() {
             for (Account a : accountRepository.findAll()) {
                 processor.updateAccount(a);  // goes through proxy
             }
         }
     }

  2. Inject self (works but unusual):

     @Service
     public class AccountService {
         @Autowired
         private AccountService self;  // injects the proxy

         public void processAll() {
             for (Account a : accountRepository.findAll()) {
                 self.updateAccount(a);  // goes through proxy
             }
         }

         @Transactional
         public void updateAccount(Account a) { ... }
     }

  3. Use programmatic transactions (see Section 7).


================================================================================
9. TRANSACTION EVENTS
================================================================================

Spring lets you listen for transaction lifecycle events using
@TransactionalEventListener.

  // Publishing an event
  @Service
  public class AccountService {

      private final ApplicationEventPublisher eventPublisher;

      @Transactional
      public void transfer(Long fromId, Long toId, BigDecimal amount) {
          // ... transfer logic ...
          eventPublisher.publishEvent(
              new TransferCompletedEvent(fromId, toId, amount)
          );
      }
  }

  // Listening to the event
  @Component
  public class TransferNotificationListener {

      @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
      public void onTransferCompleted(TransferCompletedEvent event) {
          // Send email, push notification, etc.
          // This runs ONLY if the transaction commits successfully.
      }
  }

TRANSACTION PHASES:

  ┌─────────────────────┬──────────────────────────────────────────────────┐
  │ Phase               │ When it runs                                    │
  ├─────────────────────┼──────────────────────────────────────────────────┤
  │ BEFORE_COMMIT       │ Just before the transaction commits.            │
  │ AFTER_COMMIT        │ After successful commit (DEFAULT). Most common. │
  │ AFTER_ROLLBACK      │ After the transaction rolls back.               │
  │ AFTER_COMPLETION    │ After commit or rollback (always runs).         │
  └─────────────────────┴──────────────────────────────────────────────────┘

  Tip: AFTER_COMMIT is ideal for side effects (emails, notifications, cache
  invalidation) because you know the data is actually persisted.

  Warning: By default, @TransactionalEventListener does NOT run if there
  is no active transaction. Use fallbackExecution = true to change this:

  @TransactionalEventListener(
      phase = TransactionPhase.AFTER_COMMIT,
      fallbackExecution = true  // runs even without a transaction
  )


================================================================================
QUICK REFERENCE — @TRANSACTIONAL ATTRIBUTES
================================================================================

  @Transactional(
      propagation   = Propagation.REQUIRED,        // see Section 4
      isolation     = Isolation.DEFAULT,            // see Section 5
      readOnly      = false,                        // see Section 6
      timeout       = -1,                           // seconds, -1 = no limit
      rollbackFor   = Exception.class,              // see Section 3
      noRollbackFor = EntityNotFoundException.class  // see Section 3
  )

================================================================================
END OF NOTES
================================================================================
