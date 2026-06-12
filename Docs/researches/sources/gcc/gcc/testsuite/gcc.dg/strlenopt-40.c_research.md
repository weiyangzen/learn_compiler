# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-40.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. Source comments document expected transform boundaries such as Verify that strlen calls involving uninitialized global arrays of known size are eliminated when they appear in expressions that test for results that must be true.; Verify that the expression involving the strlen call as well as whatever depends on it is eliminated from the test output. All these expressions must be trivially true.. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `elim_strings`, `elim_global_arrays`, `elim_pointer_to_arrays`, `elim_global_arrays_and_strings`, `elim_member_arrays_obj`, `keep_global_arrays`, `keep_pointer_to_arrays`, `keep_global_arrays_and_strings`, `keep_member_arrays_obj`, `keep_member_arrays_ptr`, `keep_pointers`. Named data structures: `struct MemArrays0`, `struct MemArraysX`, `struct MemArrays7`. Primary APIs and builtins: `strlen`. Relevant macros: `DIFF_MAX`, `CAT`, `CONCAT`, `FAILNAME`, `FAIL`, `ELIM_TRUE`, `ELIM_FALSE`, `KEEP`.

## Control Flow
The translation unit is organized as helper-style test functions such as `elim_strings, elim_global_arrays, elim_pointer_to_arrays, elim_global_arrays_and_strings, elim_member_arrays_obj, keep_global_arrays, keep_pointer_to_arrays, keep_global_arrays_and_strings, keep_member_arrays_obj, keep_member_arrays_ptr` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include `while` loops used to iterate over length-sensitive behavior, branching that separates optimizable and non-optimizable paths, conditional expressions that vary source or destination length knowledge. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O1 -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. The embedded comments highlight sensitive boundaries such as Verify that strlen calls involving uninitialized global arrays of known size are eliminated when they appear in expressions that test for results that must be true.; Verify that the expression involving the strlen call as well as whatever depends on it is eliminated from the test output. All these expressions must be trivially true..

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O1 -fdump-tree-optimized`. Verification directives: expects `call_in_true_branch_not_eliminated_` 0 time(s) in `optimized`; expects `call_in_false_branch_not_eliminated_` 0 time(s) in `optimized`; expects `call_made_in_true_branch_on_line_1\[0-9\]\[0-9\]\[0-9\]` 119 time(s) in `optimized`; expects `call_made_in_false_branch_on_line_1\[0-9\]\[0-9\]\[0-9\]` 119 time(s) in `optimized`.
