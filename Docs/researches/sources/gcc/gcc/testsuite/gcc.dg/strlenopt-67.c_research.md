# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-67.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses `strcmp`/`strncmp` folding, rewriting `strcpy` into constant or bounded copies, constant folding of builtin length queries. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `f4`, `f6`, `f8`. Important storage shapes are fixed-size character arrays; the file declares 4 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `__builtin_strlen`, `__builtin_strcpy`, `__builtin_abort`, `strlen`, `strcpy`, `abort`.

## Control Flow
The translation unit is organized as helper-style test functions such as `f4, f6, f8` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include branching that separates optimizable and non-optimizable paths. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -Wall -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets.

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -Wall -fdump-tree-optimized`. Verification directives: expects `abort|strlen` 0 time(s) in `optimized`.
