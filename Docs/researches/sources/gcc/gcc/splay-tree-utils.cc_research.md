# Research: sources/gcc/gcc/splay-tree-utils.cc

## Purpose
Contains selftest coverage for the generic splay-tree utilities defined in the corresponding header and template implementation files.

## Important APIs/Data Structures
- Defines a local `rootless_test_node` with `m_parent` and `m_children` fields to exercise the rootless accessors.
- Uses `splay_tree<int>`, `splay_tree_node<int>`, and `default_rootless_splay_tree<rootless_test_node *>`.
- Test helpers `lookup1`, `lookup2`, `test_lookup`, and `test_print` cover lookup modes, traversal, and printing.

## Control Flow
The test driver `splay_tree_cc_tests` allocates nodes from an obstack, inserts random data into a rooted tree, checks both lookup APIs, verifies ascending and descending traversal, tests split/remove operations, and finally constructs a degenerate parent-linked tree for rootless comparisons. The file itself does not implement tree algorithms; it validates the behavior exposed by the templated header.

## Dependencies
Depends on `splay-tree-utils.h`, `pretty-print.h`, `selftest.h`, and GCC obstack allocation support. It also uses standard algorithm/array helpers via `INCLUDE_ALGORITHM` and `INCLUDE_ARRAY`.

## Integration Points
This is the build-time validation layer for the splay-tree utility module. It ensures the generic templates work for both rooted and rootless node layouts and for both one-comparator and two-predicate lookup APIs.

## Risks
Because the implementation lives in templates elsewhere, this file only proves the tested scenarios. It does not guarantee coverage for all node accessor variants or adversarial tree shapes beyond the included datasets.

## Test/Build Signals
The whole file is a `CHECKING_P` selftest suite. Successful builds in checking mode confirm insertion, lookup, iteration order, splitting, removal, printing, and cross-node comparison semantics.
