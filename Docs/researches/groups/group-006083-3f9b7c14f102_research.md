## `sources/llvm-project/clang/test/SemaCXX/warn-thread-safety-analysis.cpp`
Purpose: an exhaustive Clang `-verify` semantic test for C++ thread-safety analysis across C++11/C++20 and both `USE_CAPABILITY=0/1`. It exercises attribute parsing, CFG-based lock-state tracking, lock expression canonicalization, substitution/remapping, smart-pointer handling, scoped lockables, try-lock flow reasoning, alias tracking, existential pattern matching, reentrant capabilities, function pointers, lambdas, and many regression cases.

Important symbols/configuration:
- `RUN:` lines enable `-Wthread-safety`, `-Wthread-safety-pointer`, `-Wthread-safety-beta`, disable negative-capability diagnostics here, and require exceptions.
- Core test fixtures are `Mutex`, `MutexLock`, `ReaderMutexLock`, `ReleasableMutexLock`, `DoubleMutexLock`, template/variadic scoped locks, and the wildcard `*` lock helpers `beginNoWarnOnReads/Writes`.
- Helper types broaden expression coverage: `SmartPtr`, `MyString`, `MyMap`, `MyContainer`, plus many local `Foo`/`Bar`/`Cell` patterns.
- Diagnostics are encoded with `expected-warning`/`expected-note`; these are the ABI of the test.

Dependencies/integration role:
- Depends on `thread-safety-annotations.h` macros such as `GUARDED_BY`, `PT_GUARDED_BY`, `LOCK_RETURNED`, `EXCLUSIVE_LOCK_FUNCTION`, `ASSERT_*`, `LOCKS_EXCLUDED`, `REENTRANT_CAPABILITY`.
- Lives in `clang/test/SemaCXX`, so it validates Sema/analyzer behavior, not runtime locking.
- Acts as a regression net for many previously fragile areas: delayed attribute parsing, out-of-line definitions, templates, constructors/destructors, lambdas, function pointers, and alias analysis.

Risks:
- Very large monolithic file; small wording or path-sensitive analysis changes can break many expectations.
- Several `FIXME` comments document known false positives/false negatives and unsupported cases, so some behavior is intentionally imperfect.
- Test coverage is broad but manually curated; semantics depend heavily on exact diagnostic text and lock-expression pretty-printing.

Study notes:
- Read it as feature clusters, not linearly: basic guarded data, shared/exclusive mismatches, required/excluded locks, lock ordering, try-lock CFG reasoning, scoped/relockable locks, `LOCK_RETURNED`, smart pointers, negative/reentrant capabilities, alias tracking.
- Many namespaces are targeted regressions or ports from GCC thread-safety tests; they show which semantic corner cases mattered historically.
- The newer/interesting areas in this snapshot are alias tracking of capabilities, support for derived smart pointers, reentrancy-depth reasoning, scoped-lock parameter annotations, and function-pointer/lambda attributes.

## `sources/llvm-project/clang/test/SemaCXX/warn-thread-safety-negative.cpp`
Purpose: focused `-verify` test for negative capabilities, i.e. requirements of the form `!mu`, with `-Wthread-safety-negative` enabled. It checks that Clang diagnoses both acquiring a lock when negative capability is required and calling functions that require a lock to be absent.

Important symbols/configuration:
- `RUN:` lines cover C++11 with `USE_CAPABILITY=0/1`, `-Wthread-safety`, `-Wthread-safety-beta`, and crucially `-Wthread-safety-negative`.
- Local fixtures are simpler than the main file: `Mutex`, `ReentrantMutex`, and `MutexLock`.
- `operator!()` on mutex types is the key enabler for negative capability expressions.
- Test namespaces:
  - `SimpleTest` checks basic `!mu` requirements, interaction with direct locking and scoped locking, and special treatment of `REENTRANT_CAPABILITY`.
  - `ScopeTest` checks name lookup/canonicalization for globals, namespace globals, and static members under negative requirements.
  - `DoubleAttribute` probes combined attributes on one declaration (`EXCLUSIVE_LOCKS_REQUIRED` plus `UNLOCK_FUNCTION`) in a template context.

Dependencies/integration role:
- Also depends on `thread-safety-annotations.h`.
- Complements the main analysis file by isolating diagnostics that are disabled there via `-Wno-thread-safety-negative`.
- Verifies negative-capability name resolution across scopes, which is important for Sema attribute binding and canonicalization.

Risks:
- Negative capability behavior is narrower and more experimental; comments like `// warning?` suggest some semantics were still under discussion.
- Diagnostic correctness depends on scope resolution (`globalMutex`, `::globalMutex`, `ns::globalMutex`, static members), making it sensitive to canonicalization bugs.
- Reentrant mutex handling is intentionally distinct; future policy changes could alter expectations.

Study notes:
- The essential rule under test is: `EXCLUSIVE_LOCKS_REQUIRED(!mu)` means the function may only be called when `mu` is not held.
- Compare `Mutex` versus `ReentrantMutex`: ordinary mutex acquisition under `!mu` warns, but reentrant acquisition is allowed.
- The file is best read as a supplement to the larger thread-safety test: it isolates negative-capability semantics without the noise of the full feature matrix.
