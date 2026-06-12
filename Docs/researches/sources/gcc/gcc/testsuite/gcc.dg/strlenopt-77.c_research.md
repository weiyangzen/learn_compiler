# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-77.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses `stpcpy` end-pointer propagation, copy-size propagation through `memcpy`, rewriting `strcpy` into constant or bounded copies, rewriting concatenation chains. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `lower_bound_assign_1`, `lower_bound_assign_2`, `lower_bound_assign_3`, `lower_bound_memcpy`, `lower_bound_memcpy_memcpy_2`, `lower_bound_memcpy_memcpy_3`, `lower_bound_strcpy_strcat_assign`. Important storage shapes are fixed-size character arrays; the file declares 1 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `strlen`, `strcpy`, `strcat`, `stpcpy`, `memcpy`. Relevant macros: `CAT`, `CONCAT`, `FAILNAME`, `FAIL`, `ASSERT_ELIM`.

## Control Flow
The translation unit is organized as helper-style test functions such as `lower_bound_assign_1, lower_bound_assign_2, lower_bound_assign_3, lower_bound_memcpy, lower_bound_memcpy_memcpy_2, lower_bound_memcpy_memcpy_3, lower_bound_strcpy_strcat_assign` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include `while` loops used to iterate over length-sensitive behavior, branching that separates optimizable and non-optimizable paths. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -Wall -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets.

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -Wall -fdump-tree-optimized`. Verification directives: expects `call_in_true_branch_not_eliminated_` 0 time(s) in `optimized`.
