# Research: sources/gcc/gcc/typed-splay-tree.cc

## Purpose
This file contains selftests for `typed_splay_tree`, GCC's type-safe wrapper around the older libiberty-style splay tree implementation.

## Important APIs/Data Structures
The main entry point is `selftest::typed_splay_tree_cc_tests`, which currently runs `test_str_to_int`. The test constructs `typed_splay_tree<const char *, int>` using `strcmp` as the comparator and exercises `insert`, `remove`, `lookup`, `predecessor`, `successor`, `min`, `max`, and `foreach`. The callback `append_cb` collects traversal output into an `auto_vec<int>`.

## Control Flow
When `CHECKING_P` is enabled, `typed_splay_tree_cc_tests` invokes a single scenario: populate the tree with four ordered string keys, remove one entry, validate point lookups, validate predecessor/successor queries, then perform an in-order traversal and confirm the visited value order. Outside checked builds, the file contributes no runtime behavior.

## Dependencies
It depends on `typed-splay-tree.h` for the template implementation and `selftest.h` for assertions. The test uses GCC utility containers such as `auto_vec`.

## Integration Points
This file integrates with GCC's checked-build selftest harness. It does not expose production APIs, but it is the main direct behavioral check that the template implementation in the header still satisfies basic splay-tree operations.

## Risks
Coverage is intentionally narrow. The test verifies a simple ordered-key scenario but does not stress deletion corner cases, duplicate-key replacement, empty-tree traversal, or custom deleter behavior. Failures here still provide useful regression detection because the implementation is heavily inline and otherwise easy to break silently.

## Test/Build Signals
The explicit signal is `typed_splay_tree_cc_tests` in checking builds. Normal builds only validate that the header compiles. If the selftest fails, likely culprits are incorrect splaying, traversal ordering, or removal logic in `typed-splay-tree.h`.
