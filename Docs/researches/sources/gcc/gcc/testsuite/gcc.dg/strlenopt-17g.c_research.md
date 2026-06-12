# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-17g.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses `strcmp`/`strncmp` folding, `mempcpy` end-pointer propagation, `stpcpy` end-pointer propagation, elimination or preservation of `strchr(..., 0)`. Source comments document expected transform boundaries such as This strlen stays.; This strlen can be optimized away..

## Important APIs/Data Structures
Defined functions: `foo`, `bar`, `main`. Primary APIs and builtins: `strlen`, `strcpy`, `strcat`, `stpcpy`, `memcpy`, `mempcpy`, `strchr`, `strcmp`, `abort`. Relevant macros: `USE_GNU`.

## Control Flow
Helper routines `foo, bar` set up copy or comparison scenarios, and `main` drives those scenarios with concrete buffers or inputs and aborts on any mismatch. Visible control-flow features include branching that separates optimizable and non-optimizable paths. Because `dg-do` is `run`, runtime buffer contents, returned pointers, and computed lengths are also checked with `abort()`.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: GNU libc-style extensions such as `stpcpy` or `mempcpy`, GNU/Linux or uClinux runtime support for target-gated tests, compiler options `-O2 -fdump-tree-strlen`.

## Integration Points
Hooks into DejaGnu through `strlen1` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Runtime assertions validate both semantic behavior and whether optimization preserved exact byte layouts or returned end pointers. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets. Comparison-related cases guard against proving equality, inequality, or prefix relationships from insufficient length information. The embedded comments highlight sensitive boundaries such as This strlen stays.; This strlen can be optimized away..

## Test/Build Signals
`dg-do` mode is `run`. Compile options: `-O2 -fdump-tree-strlen`. Target/build qualifiers: `/* { dg-do run { target *-*-linux* *-*-gnu* *-*-uclinux* } } */`. Verification directives: expects `strlen \\(` 1 time(s) in `strlen1`; expects `memcpy \\(` 3 time(s) in `strlen1`; expects `mempcpy \\(` 0 time(s) in `strlen1`; expects `strcpy \\(` 0 time(s) in `strlen1`; plus 3 more dump assertion(s).
