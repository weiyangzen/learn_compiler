# Research: sources/gcc/gcc/ordered-hash-map-tests.cc

## Purpose
`ordered-hash-map-tests.cc` is the selftest file for `ordered_hash_map`. It verifies that the container preserves insertion order while supporting lookup, insertion, removal, reinsertion, copy construction, and use with both default string-key hashing and explicit integer hash traits.

## Important APIs/data structures
- `get_kv_pairs`: test helper template that walks a map through `begin()`/`end()` and materializes ordered key/value pairs into `auto_vec<std::pair<...>>`.
- `test_map_of_strings_to_int`: exercises `ordered_hash_map<const char *, int>`.
- `test_map_of_int_to_strings`: exercises `ordered_hash_map<int_hash<int, EMPTY, DELETED>, const char *>`.
- `test_removal`: verifies removal semantics and reinsertion order behavior.
- `test_copy_ctor`: verifies copy-constructor isolation between source and copy.
- `ordered_hash_map_tests_cc_tests`: exported selftest entry point.
- The file relies heavily on `ASSERT_EQ`, `ASSERT_TRUE`, and `ASSERT_STREQ`-style selftest assertions from `selftest.h`.

## Control flow
- Compilation is gated by `#if CHECKING_P`, so the file only participates in checking/selftest builds.
- `ordered_hash_map_tests_cc_tests` runs four focused test cases in sequence.
- Each test follows the same pattern:
  - Construct a fresh `ordered_hash_map`.
  - Assert initial emptiness and failed lookups.
  - Populate the map using `put` and `get_or_insert`.
  - Validate element count and keyed retrieval.
  - Iterate with `begin()`/`end()` and compare the observed order against insertion order.
- `test_removal` adds a second phase where an inserted key is removed, the container is rechecked as empty, then the same key is reinserted with a new value to verify that the map remains usable after deletion.
- `test_copy_ctor` checks that the copy keeps its own data after the source map is mutated.

## Dependencies
- Includes the usual GCC support headers (`config.h`, `system.h`, `coretypes.h`, `tm.h`) plus many tree/symtab/layout headers needed by the selftest environment.
- Depends directly on `ordered-hash-map.h`, `hash-set.h`, `fixed-value.h`, and `selftest.h`.
- Uses `int_hash` for the integer-key test and `auto_vec` as the temporary ordered-pair collector.

## Integration points
- The file is coupled to `ordered_hash_map`'s exposed API: `put`, `get`, `get_or_insert`, `remove`, `elements`, copy construction, and iterator semantics.
- It integrates with GCC's selftest framework through `ordered_hash_map_tests_cc_tests`, which is expected to be called by a higher-level selftest registry in checking builds.
- The integer-key test demonstrates integration with GCC hash traits by supplying `int_hash` explicitly.

## Risks
- Coverage is intentionally behavioral rather than exhaustive. It checks insertion order and basic mutation but does not stress `empty()`, iterator invalidation, large-map growth, duplicate updates beyond simple replacement, or repeated deletion patterns.
- The tests rely on pointer-stable string literals for `const char *` keys, so they validate container semantics but not ownership or lifetime behavior for dynamic strings.
- Since the file is `CHECKING_P`-only, regressions can escape non-checking builds if the selftest suite is not routinely run.

## Test/build signals
- The entire file is a build-time test signal guarded by `CHECKING_P`.
- The named entry point `ordered_hash_map_tests_cc_tests` is the signal that the translation unit participates in GCC's selftest harness.
- The assertions document the expected observable contract of `ordered_hash_map`: element counting, lookup success/failure, stable insertion order, deletion behavior, and copy independence.
