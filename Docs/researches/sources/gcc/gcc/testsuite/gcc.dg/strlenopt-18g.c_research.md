# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-18g.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses `stpcpy` end-pointer propagation, elimination or preservation of `strchr(..., 0)`, copy-size propagation through `memcpy`, rewriting `strcpy` into constant or bounded copies.

## Important APIs/Data Structures
Defined functions: `fn1`, `main`. Important storage shapes are fixed-size character arrays; the file declares 1 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `strlen`, `strcpy`, `strcat`, `stpcpy`, `memcpy`, `strchr`, `memcmp`, `abort`. Relevant macros: `USE_GNU`.

## Control Flow
Helper routines `fn1` set up copy or comparison scenarios, and `main` drives those scenarios with concrete buffers or inputs and aborts on any mismatch. Visible control-flow features include `switch`-based selection of alternate string literals or ranges, bounded `for` loops over evolving string state, branching that separates optimizable and non-optimizable paths, conditional expressions that vary source or destination length knowledge. Because `dg-do` is `run`, runtime buffer contents, returned pointers, and computed lengths are also checked with `abort()`.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: GNU libc-style extensions such as `stpcpy` or `mempcpy`, GNU/Linux or uClinux runtime support for target-gated tests, compiler options `-O2 -fdump-tree-strlen`.

## Integration Points
Hooks into DejaGnu through `strlen1` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Runtime assertions validate both semantic behavior and whether optimization preserved exact byte layouts or returned end pointers. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets.

## Test/Build Signals
`dg-do` mode is `run`. Compile options: `-O2 -fdump-tree-strlen`. Target/build qualifiers: `/* { dg-do run { target *-*-linux* *-*-gnu* *-*-uclinux* } } */`. Verification directives: expects `strlen \\(` 0 time(s) in `strlen1`; expects `memcpy \\(` 4 time(s) in `strlen1`; expects `strcpy \\(` 0 time(s) in `strlen1`; expects `strcat \\(` 0 time(s) in `strlen1`; plus 2 more dump assertion(s).
