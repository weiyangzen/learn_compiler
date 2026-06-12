# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-50.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. Source comments document expected transform boundaries such as Verify that strlen() of substrings within a string literal are correctly folded.; Verify that strlen() of substrings within a fully initialized array are correctly folded.. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `test_literal`, `test_array`, `test_array_ref_plus`, `test_array_ref`. Important storage shapes are fixed-size character arrays; the file declares 2 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `strlen`. Relevant macros: `CONCAT`, `CAT`, `FAILNAME`, `FAIL`, `ELIM`, `T`, `STR`.

## Control Flow
The translation unit is organized as helper-style test functions such as `test_literal, test_array, test_array_ref_plus, test_array_ref` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include `while` loops used to iterate over length-sensitive behavior, branching that separates optimizable and non-optimizable paths. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -Wall -fdump-tree-gimple -fdump-tree-ccp`.

## Integration Points
Hooks into DejaGnu through `strlen1` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. The embedded comments highlight sensitive boundaries such as Verify that strlen() of substrings within a string literal are correctly folded.; Verify that strlen() of substrings within a fully initialized array are correctly folded..

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -Wall -fdump-tree-gimple -fdump-tree-ccp`. Verification directives: expects `strlen1` 0 time(s) in `gimple`; expects `call_in_true_branch_not_eliminated` 0 time(s) in `ccp1`.
