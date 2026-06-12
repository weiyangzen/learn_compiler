# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-57.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `test_var_flexarray_cst_off`, `test_ptr_flexarray_cst_off`, `test_ptr_flexarray_var_off`. Named data structures: `struct A0`, `struct A1`, `struct A9`, `struct Ax`. Primary APIs and builtins: `strlen`.

## Control Flow
The translation unit is organized as helper-style test functions such as `test_var_flexarray_cst_off, test_ptr_flexarray_cst_off, test_ptr_flexarray_var_off` and relies on optimizer dumps instead of a runtime driver. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -Wall -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain.

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -Wall -fdump-tree-optimized`. Verification directives: expects `strlen` 12 time(s) in `optimized`.
