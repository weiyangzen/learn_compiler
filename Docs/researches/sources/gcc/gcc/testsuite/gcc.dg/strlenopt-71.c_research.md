# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-71.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses rewriting `strcpy` into constant or bounded copies, rewriting concatenation chains. Source comments document expected transform boundaries such as Prevent the optimizer from detemining invariants from prior tests..

## Important APIs/Data Structures
Defined functions: `__attribute__`, `i16_1`, `i16_2`, `i32_1`, `i32_2`, `i32_3`, `i32_4`, `main`. Important storage shapes are fixed-size character arrays; the file declares 1 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `__builtin_abort`, `__builtin_printf`, `strlen`, `strcpy`, `strcat`, `memset`, `memcmp`. Relevant macros: `CHAR_BIT`, `NOIPA`, `VERIFY`, `ELT`.

## Control Flow
Helper routines `__attribute__, i16_1, i16_2, i32_1, i32_2, i32_3, i32_4` set up copy or comparison scenarios, and `main` drives those scenarios with concrete buffers or inputs and aborts on any mismatch. Visible control-flow features include `while` loops used to iterate over length-sensitive behavior, branching that separates optimizable and non-optimizable paths, conditional expressions that vary source or destination length knowledge. Because `dg-do` is `run`, runtime buffer contents, returned pointers, and computed lengths are also checked with `abort()`.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -Wall`.

## Integration Points
Hooks into DejaGnu mainly through `dg-do` and option directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Runtime assertions validate both semantic behavior and whether optimization preserved exact byte layouts or returned end pointers.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets. The embedded comments highlight sensitive boundaries such as Prevent the optimizer from detemining invariants from prior tests..

## Test/Build Signals
`dg-do` mode is `run`. Compile options: `-O2 -Wall`. No explicit `scan-tree-dump*` directive is present; the signal is successful execution or successful compilation without leaving the guarded failure path reachable.
