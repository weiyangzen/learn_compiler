# Research: sources/gcc/gcc/ggc-tests.cc

## Purpose

`ggc-tests.cc` is GCC's selftest file for the garbage collector and GTY/gengtype integration. It builds small rooted object graphs using different GTY annotations and verifies that marking, collection, finalization, inheritance handling, user hooks, and conditional checked/unchecked build behavior all work as expected.

## Important APIs/data structures

- Test fixtures with GTY annotations:
  - `test_struct`
  - `test_of_length`
  - `test_other`
  - `test_of_union`
  - `test_struct_with_dtor`
  - `example_base`, `some_subclass`, `some_other_subclass`
  - `test_node`
  - `user_struct`
- Representative GTY features covered:
  - plain roots
  - `length`
  - `tag` / `desc`
  - deletable globals
  - destructor-based finalization
  - inheritance and base-pointer marking
  - `chain_next` / `chain_prev`
  - `user` custom marking and PCH hooks
- Root globals such as `root_test_struct`, `root_test_of_union_1`, `root_test_node`, and `dummy_unittesting_tree`
- Test entry point: `selftest::ggc_tests_cc_tests`
- Unchecked-build fallback root tables:
  - `gt_ggc_r_gt_ggc_tests_h`
  - `gt_ggc_rd_gt_ggc_tests_h`

## Control flow

1. Under `CHECKING_P`, the file defines GTY-marked test objects and a series of `test_*` functions.
2. Each test allocates objects with GC allocation helpers, sets up references, forces a collection with `ggc_collect (GGC_COLLECT_FORCE)`, and then asserts expected liveness or side effects with selftest macros.
3. `ggc_tests_cc_tests` runs the suite sequentially:
   - basic rooted struct traversal
   - variable-length GTY arrays
   - tagged unions and descriptor functions
   - destructor/finalizer invocation
   - deletable roots being nulled
   - inheritance traversal through both dynamic and base pointers
   - chain traversal without deep recursion problems
   - user-provided marking/PCH callbacks
   - tree-node marking smoke test
4. In non-checking builds, the real tests are omitted, but dummy root tables are emitted so generated gtype files can still link.

## Dependencies

- Core GC-visible tree types: `tree-core.h`, `tree.h`
- Selftest framework: `selftest.h`
- Standard GCC runtime headers: `config.h`, `system.h`, `coretypes.h`
- Generated GTY output: `gt-ggc-tests.h` in checking builds

## Integration points

- Directly validates collector behavior implemented by `ggc-page.cc`.
- Exercises GTY/gengtype-generated walkers and roots, making it a regression net for the code-generation pipeline as well as the collector runtime.
- The `user_struct` hooks validate custom `gt_ggc_mx` / `gt_pch_nx` integration points used by specialized GTY types.
- The unchecked-build dummy root tables are an integration hack to satisfy references from generated `gtype-*.c` files despite the tests being compiled out.

## Risks

- Coverage is intentionally focused and finite; it proves representative GTY features, not the full space of collector or PCH behaviors.
- The `chain_next` stress test uses a deliberately small count for runtime reasons, so it checks functionality more than worst-case recursion depth.
- Checked and unchecked builds intentionally diverge, and the comments note that this implies PCH incompatibility between the two modes.

## Test/build signals

- This file is itself the strongest test signal for the GC subsystem in checking builds.
- Assertions confirm both reachability and side effects such as destructor counts and deletable-root nulling.
- Inclusion of `gt-ggc-tests.h` confirms gengtype processed the GTY annotations successfully.
- The unchecked-build dummy root tables provide a link-time signal that generated gtype references still resolve when tests are compiled out.
