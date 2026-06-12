# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-38.c

## Purpose
Regression test for `PR tree-optimization/83444`. The scenario stresses rewriting `strcpy` into constant or bounded copies. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `foo`, `bar`, `baz`, `boo`. Named data structures: `struct S`. Primary APIs and builtins: `strlen`, `strcpy`, `abort`.

## Control Flow
The translation unit is organized as helper-style test functions such as `foo, bar, baz, boo` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include branching that separates optimizable and non-optimizable paths. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets.

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -fdump-tree-optimized`. Verification directives: expects `abort \\(\\)` to be absent from `optimized`.
