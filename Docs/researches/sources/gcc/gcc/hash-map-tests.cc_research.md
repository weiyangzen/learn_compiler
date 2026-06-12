# Research: sources/gcc/gcc/hash-map-tests.cc

## Purpose
Provides `CHECKING_P` selftests for `hash_map`, covering basic CRUD behavior, trait-driven key semantics, value lifetime rules, expansion behavior, and edge cases around nonzero empty markers.

## Important APIs/data structures
- Test entry point: `selftest::hash_map_tests_cc_tests()`.
- Behavioral tests: `test_map_of_strings_to_int`, `test_map_of_int_to_strings`, `test_nonzero_empty_key`.
- Lifetime tests: `test_map_of_type_with_ctor_and_dtor`, `test_map_of_type_with_ctor_and_dtor_expand`.
- Instrumented value type `hash_map_test_val_t`/`val_t` tracks default construction, copying, assignment, and destruction through static counters.
- Uses `hash_map`, `int_hash`, `nofree_string_hash`, `prime_tab`, and `hash_table_higher_prime_index`.

## Control flow
Each static test constructs a map, performs operations, and asserts invariants with `ASSERT_*`. The expansion test mirrors internal `hash_table` growth logic to predict when rehashing should happen and how many moved objects/destructors should be observed, then validates those expectations against `val_t` counters.

## Dependencies
- Includes GCC runtime headers plus `hash-set.h`, `fixed-value.h`, `alias.h`, `symtab.h`, tree headers, `stringpool.h`, and `selftest.h`.
- Compiled only when `CHECKING_P` is true.

## Integration points
- Exercises the public `hash_map` API exactly the way other GCC passes use it: `put`, `get`, `get_or_insert`, `remove`, `empty`, `elements`, and trait-specialized maps.
- Validates the interaction between `hash_map` and the lower-level `hash_table` growth policy via `prime_tab` and `hash_table_higher_prime_index`.

## Risks
- Tests intentionally encode assumptions about current resizing thresholds and move/destructor behavior; implementation changes in `hash_table` may require test updates even if user-visible behavior stays correct.
- Some scenarios avoid unstable pointer hashing by switching to integer keys, which means pointer-hash collision behavior is only lightly covered.
- Copy assignment remains untested due to the disabled `pr90959` block.

## Test/build signals
- This file is itself the test signal for `hash_map`.
- The `CHECKING_P` guard means these tests only contribute in checking-enabled builds.
- Assertions cover duplicate insertion, deletion of absent keys, trait semantics for pointer-vs-string identity, object lifetime accounting, expansion, and nonzero empty-key clearing.
