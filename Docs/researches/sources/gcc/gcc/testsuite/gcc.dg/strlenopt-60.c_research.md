# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-60.c

## Purpose
Regression test for `PR tree-optimization/89500`. The scenario stresses `strnlen` range reasoning, copy-size propagation through `memcpy`. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `f1`, `f2`, `f3`, `f4`, `f5`, `f6`. Important storage shapes are fixed-size character arrays; the file declares 6 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `strnlen`, `memcpy`.

## Control Flow
The translation unit is organized as helper-style test functions such as `f1, f2, f3, f4, f5, f6` and relies on optimizer dumps instead of a runtime driver. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets.

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -fdump-tree-optimized`. Verification directives: expects `return 10;` 2 time(s) in `optimized`; expects `return 5;` 1 time(s) in `optimized`; expects `return 0;` 2 time(s) in `optimized`; expects `strnlen ` 1 time(s) in `optimized`.
