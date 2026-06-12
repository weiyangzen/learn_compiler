# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-2.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses `strcmp`/`strncmp` folding, `stpcpy` end-pointer propagation, elimination or preservation of `strchr(..., 0)`, copy-size propagation through `memcpy`. Source comments document expected transform boundaries such as This strcpy can be optimized into memcpy, using the remembered strlen (p).; This strcpy can be optimized into memcpy, using the remembered strlen (r)..

## Important APIs/Data Structures
Defined functions: `foo`, `main`. Important storage shapes are fixed-size character arrays; the file declares 1 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `strlen`, `strcpy`, `strcat`, `stpcpy`, `memcpy`, `strchr`, `strcmp`, `free`, `abort`.

## Control Flow
Helper routines `foo` set up copy or comparison scenarios, and `main` drives those scenarios with concrete buffers or inputs and aborts on any mismatch. Visible control-flow features include branching that separates optimizable and non-optimizable paths. Because `dg-do` is `run`, runtime buffer contents, returned pointers, and computed lengths are also checked with `abort()`.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -fdump-tree-strlen`.

## Integration Points
Hooks into DejaGnu through `strlen1` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Runtime assertions validate both semantic behavior and whether optimization preserved exact byte layouts or returned end pointers. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets. Comparison-related cases guard against proving equality, inequality, or prefix relationships from insufficient length information. The embedded comments highlight sensitive boundaries such as This strcpy can be optimized into memcpy, using the remembered strlen (p).; This strcpy can be optimized into memcpy, using the remembered strlen (r)..

## Test/Build Signals
`dg-do` mode is `run`. Compile options: `-O2 -fdump-tree-strlen`. Verification directives: expects `strlen \\(` 2 time(s) in `strlen1`; expects `memcpy \\(` 5 time(s) in `strlen1`; expects `strcpy \\(` 0 time(s) in `strlen1`; expects `strcat \\(` 0 time(s) in `strlen1`; plus 2 more dump assertion(s).
