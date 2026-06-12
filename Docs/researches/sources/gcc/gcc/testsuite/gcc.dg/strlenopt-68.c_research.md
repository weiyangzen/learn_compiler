# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-68.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses copy-size propagation through `memcpy`, rewriting `strcpy` into constant or bounded copies. Source comments document expected transform boundaries such as Same as aabove but with memcpy creating a string at least four characters long..

## Important APIs/Data Structures
Defined functions: `equal_4_gs0_gs3_ga5_m1`, `equal_4_gs0_gs3_ga5_0`, `equal_4_gs0_gs3_ga5_p1`, `equal_4_gs0_ga5_gs3_m1`, `equal_4_gs0_ga5_gs3_0`, `equal_4_gs0_ga5_gs3_p1`, `equal_4_ga5_gs0_gs3_m1`, `equal_4_ga5_gs0_gs3_0`, `equal_4_ga5_gs0_gs3_p1`, `equal_4_ga5_gs3_gs0_m1`, `equal_4_ga5_gs3_gs0_0`, `equal_4_ga5_gs3_gs0_p1`, `equal_4_gs3_gs0_ga5_m1`, `equal_4_gs3_gs0_ga5_0`. Named data structures: `struct S`. Primary APIs and builtins: `__builtin_abort`, `__builtin_printf`, `strcpy`, `memcpy`, `memset`, `snprintf`. Relevant macros: `A`.

## Control Flow
Helper routines `equal_4_gs0_gs3_ga5_m1, equal_4_gs0_gs3_ga5_0, equal_4_gs0_gs3_ga5_p1, equal_4_gs0_ga5_gs3_m1, equal_4_gs0_ga5_gs3_0, equal_4_gs0_ga5_gs3_p1, equal_4_ga5_gs0_gs3_m1, equal_4_ga5_gs0_gs3_0, equal_4_ga5_gs0_gs3_p1, equal_4_ga5_gs3_gs0_m1` set up copy or comparison scenarios, and `main` drives those scenarios with concrete buffers or inputs and aborts on any mismatch. Visible control-flow features include conditional expressions that vary source or destination length knowledge. Because `dg-do` is `run`, runtime buffer contents, returned pointers, and computed lengths are also checked with `abort()`.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -Wall`.

## Integration Points
Hooks into DejaGnu mainly through `dg-do` and option directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Runtime assertions validate both semantic behavior and whether optimization preserved exact byte layouts or returned end pointers.

## Risks
Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets. The embedded comments highlight sensitive boundaries such as Same as aabove but with memcpy creating a string at least four characters long..

## Test/Build Signals
`dg-do` mode is `run`. Compile options: `-O2 -Wall`. No explicit `scan-tree-dump*` directive is present; the signal is successful execution or successful compilation without leaving the guarded failure path reachable.
