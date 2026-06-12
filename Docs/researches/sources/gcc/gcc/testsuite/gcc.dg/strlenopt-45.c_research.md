# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-45.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses `strnlen` range reasoning. Source comments document expected transform boundaries such as The length of a string stored in a one-element array must be zero. The result reported by strnlen() for such an array can be non-zero only when the bound is equal to 1 (in which case the result must be one).. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `elim_strnlen_arr_cst`, `elim_strnlen_str_cst`, `elim_strnlen_range`, `keep_strnlen_arr_cst`, `keep_strnlen_memarr_cst`. Named data structures: `struct FlexArrays`. Primary APIs and builtins: `strlen`, `strnlen`, `abort`. Relevant macros: `PTRDIFF_MAX`, `SIZE_MAX`, `CAT`, `CONCAT`, `FAILNAME`, `FAIL`, `ELIM`, `KEEP`.

## Control Flow
The translation unit is organized as helper-style test functions such as `elim_strnlen_arr_cst, elim_strnlen_str_cst, elim_strnlen_range, keep_strnlen_arr_cst, keep_strnlen_memarr_cst` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include `while` loops used to iterate over length-sensitive behavior, branching that separates optimizable and non-optimizable paths, conditional expressions that vary source or destination length knowledge. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -Wall -Wno-stringop-overflow -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. The embedded comments highlight sensitive boundaries such as The length of a string stored in a one-element array must be zero. The result reported by strnlen() for such an array can be non-zero only when the bound is equal to 1 (in which case the result must be one)..

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -Wall -Wno-stringop-overflow -fdump-tree-optimized`. Verification directives: expects `call_in_true_branch_not_eliminated_` 0 time(s) in `optimized`; expects `call_made_in_true_branch_on_line_1\[0-9\]\[0-9\]\[0-9\]` 13 time(s) in `optimized`; expects `call_made_in_false_branch_on_line_1\[0-9\]\[0-9\]\[0-9\]` 13 time(s) in `optimized`.
