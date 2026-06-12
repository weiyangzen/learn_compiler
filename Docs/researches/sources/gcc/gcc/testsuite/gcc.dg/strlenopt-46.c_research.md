# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-46.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses `strnlen` range reasoning, rewriting `strcpy` into constant or bounded copies.

## Important APIs/Data Structures
Defined functions: `f0`, `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `fx`, `g2`, `g7`, `gx`, `main`, `strnlen`. Important storage shapes are fixed-size character arrays; the file declares 1 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `strlen`, `strnlen`, `strcpy`, `abort`. Relevant macros: `NOIPA`.

## Control Flow
Helper routines `f0, f1, f2, f3, f4, f5, f6, fx, g2, g7` set up copy or comparison scenarios, and `main` drives those scenarios with concrete buffers or inputs and aborts on any mismatch. Visible control-flow features include `while` loops used to iterate over length-sensitive behavior, branching that separates optimizable and non-optimizable paths, conditional expressions that vary source or destination length knowledge. Because `dg-do` is `run`, runtime buffer contents, returned pointers, and computed lengths are also checked with `abort()`.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -Wall -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Runtime assertions validate both semantic behavior and whether optimization preserved exact byte layouts or returned end pointers. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets.

## Test/Build Signals
`dg-do` mode is `run`. Compile options: `-O2 -Wall -fdump-tree-optimized`. Verification directives: expects `= strnlen` 7 time(s) in `optimized`.
