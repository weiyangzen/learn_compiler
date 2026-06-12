# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-82.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses copy-size propagation through `memcpy`, rewriting `strcpy` into constant or bounded copies. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `elim_char_array_init_consecutive`, `elim_char_array_cpy_consecutive`, `elim_clear_char_array_cpy_consecutive`, `elim_struct_init_consecutive`, `elim_struct_array_init_consecutive`, `elim_struct_init_nonconsecutive`, `elim_struct_assign_tmp_nonconsecutive`, `elim_struct_assign_cst_nonconsecutive`, `elim_struct_copy_cst_nonconsecutive`, `keep_init_nonconsecutive`, `keep_assign_tmp_nonconsecutive`. Named data structures: `struct Consec`, `struct NonConsec`. Primary APIs and builtins: `strlen`, `strcpy`, `memcpy`. Relevant macros: `CAT`, `CONCAT`, `FAILNAME`, `FAIL`, `ELIM`, `KEEP`, `STR10`, `STR20`, `STR30`, `STR40`.

## Control Flow
The translation unit is organized as helper-style test functions such as `elim_char_array_init_consecutive, elim_char_array_cpy_consecutive, elim_clear_char_array_cpy_consecutive, elim_struct_init_consecutive, elim_struct_array_init_consecutive, elim_struct_init_nonconsecutive, elim_struct_assign_tmp_nonconsecutive, elim_struct_assign_cst_nonconsecutive, elim_struct_copy_cst_nonconsecutive, keep_init_nonconsecutive` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include `while` loops used to iterate over length-sensitive behavior, branching that separates optimizable and non-optimizable paths. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -Wall -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets.

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -Wall -fdump-tree-optimized`. Target/build qualifiers: `{ dg-do compile { target { { i?86-*-* x86_64-*-* } && lp64 } } }`. Verification directives: expects `call_in_true_branch_not_eliminated_` 0 time(s) in `optimized`; expects `call_made_in_true_branch_on_line_1\[0-9\]\[0-9\]\[0-9\]` 8 time(s) in `optimized`; expects `call_made_in_false_branch_on_line_1\[0-9\]\[0-9\]\[0-9\]` 8 time(s) in `optimized`.
