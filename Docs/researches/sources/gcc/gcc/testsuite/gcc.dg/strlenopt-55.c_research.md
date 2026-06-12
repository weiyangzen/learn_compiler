# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-55.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses `strcmp`/`strncmp` folding. Source comments document expected transform boundaries such as Verify that all three character arrays have the same length as the string literal they are initialized with.; Verify that all three character arrays have the same contents as the string literal they are initialized with.. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `T`, `test_large_string_size`. Important storage shapes are fixed-size character arrays; the file declares 15 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `strlen`, `strcmp`, `memcmp`. Relevant macros: `S`, `CONCAT`, `CAT`, `FAILNAME`, `FAIL`, `ELIM`, `T`, `MAX`.

## Control Flow
The translation unit is organized as helper-style test functions such as `T, test_large_string_size` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include `while` loops used to iterate over length-sensitive behavior, branching that separates optimizable and non-optimizable paths. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O1 -Wall -fdump-tree-gimple -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized`, `strlen1` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Comparison-related cases guard against proving equality, inequality, or prefix relationships from insufficient length information. The embedded comments highlight sensitive boundaries such as Verify that all three character arrays have the same length as the string literal they are initialized with.; Verify that all three character arrays have the same contents as the string literal they are initialized with..

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O1 -Wall -fdump-tree-gimple -fdump-tree-optimized`. Target/build qualifiers: `{ dg-require-effective-target large_initializer } */`. Verification directives: expects `strlen1` 0 time(s) in `gimple`; expects `memcmp` 0 time(s) in `gimple`; expects `strcmp` 0 time(s) in `gimple`; expects `call_in_true_branch_not_eliminated` 0 time(s) in `optimized`.
