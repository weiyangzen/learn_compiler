# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-41.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses constant folding of builtin length queries. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `length`, `check_length_cst`, `check_length_var`. Primary APIs and builtins: `__builtin_strlen`, `__builtin_abort`, `strlen`, `abort`.

## Control Flow
The translation unit is organized as helper-style test functions such as `length, check_length_cst, check_length_var` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include branching that separates optimizable and non-optimizable paths. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O1 -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain.

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O1 -fdump-tree-optimized`. Verification directives: expects `abort` 1 time(s) in `optimized`; expects `strlen` 1 time(s) in `optimized`.
