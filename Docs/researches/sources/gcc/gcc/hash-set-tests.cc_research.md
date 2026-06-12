# Research: sources/gcc/gcc/hash-set-tests.cc

## Purpose
Provides `CHECKING_P` selftests for `hash_set`, validating insertion/removal semantics, eager vs lazy table instantiation, iterator behavior, duplicate detection, and object lifetime handling for nontrivial element types.

## Important APIs/data structures
- Test entry point: `selftest::hash_set_tests_cc_tests()`.
- Tests: `test_set_of_strings`, `test_set_of_type_with_ctor_and_dtor`.
- Instrumented element type `hash_set_test_value_t`/`val_t` with static lifecycle counters.
- Custom descriptor `value_hash_traits` adapts `val_t` to `hash_set` by hashing/comparing `val`.

## Control flow
The string test exercises both `hash_set<const char *>` and lazy `hash_set<const char *, true>`, verifying emptiness, membership, duplicate adds, iteration, and removal. The typed-value test inserts and removes instrumented objects and checks that only the expected constructors/copies/destructors run.

## Dependencies
- Includes `hash-set.h` and `selftest.h`, plus basic GCC configuration headers.
- Compiled only under `CHECKING_P`.

## Integration points
- Exercises the public set API that production passes use: `add`, `contains`, `remove`, `elements`, iterator traversal, and lazy table mode.
- Demonstrates how callers provide custom descriptor traits for nontrivial stored values.

## Risks
- Iterator-order expectations are intentionally weak because the hash set is unordered; tests only assert membership and uniqueness.
- The lazy-table path has narrower coverage than the eager path and focuses mostly on basic membership/iteration.
- Custom `value_hash_traits` manually invokes the destructor in `remove`, so it doubles as a reminder that trait authors own lifetime correctness.

## Test/build signals
- This file is the direct selftest coverage for `hash_set`.
- Assertions cover duplicate insertion, absent removal, lazy allocation, and nontrivial object lifetime accounting.
