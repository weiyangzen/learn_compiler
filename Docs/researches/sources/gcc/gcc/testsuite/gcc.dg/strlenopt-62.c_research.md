# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-62.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses rewriting `strcpy` into constant or bounded copies. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `test_char_vla_local`, `test_int16_vla_local`, `test_int_vla_local`, `test_char_array_ptr`, `test_int16_array_ptr`. Primary APIs and builtins: `strlen`, `strcpy`. Relevant macros: `CONCAT`, `CAT`, `FAILNAME`, `FAIL`, `ELIM`, `ARGS`, `T`, `T`.

## Control Flow
The translation unit is organized as helper-style test functions such as `test_char_vla_local, test_int16_vla_local, test_int_vla_local, test_char_array_ptr, test_int16_array_ptr` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include `while` loops used to iterate over length-sensitive behavior, branching that separates optimizable and non-optimizable paths. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -Wall -fdump-tree-gimple -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets.

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -Wall -fdump-tree-gimple -fdump-tree-optimized`. Verification directives: expects `strlen` 0 time(s) in `optimized`; expects `not_eliminated` 0 time(s) in `optimized`.
