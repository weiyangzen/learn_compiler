# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-74.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses copy-size propagation through `memcpy`.

## Important APIs/Data Structures
Defined functions: `main`. Important storage shapes are fixed-size character arrays; the file declares 4 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `__builtin_printf`, `strlen`, `memcpy`, `memset`, `abort`. Relevant macros: `NOIPA`, `CAT`, `CONCAT`, `UNIQ_NAME`, `VERIFY`, `T`.

## Control Flow
`main` performs the complete setup, operation, and assertion sequence directly. Visible control-flow features include branching that separates optimizable and non-optimizable paths, conditional expressions that vary source or destination length knowledge. Because `dg-do` is `run`, runtime buffer contents, returned pointers, and computed lengths are also checked with `abort()`.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -Wall`.

## Integration Points
Hooks into DejaGnu mainly through `dg-do` and option directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Runtime assertions validate both semantic behavior and whether optimization preserved exact byte layouts or returned end pointers.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets.

## Test/Build Signals
`dg-do` mode is `run`. Compile options: `-O2 -Wall`. No explicit `scan-tree-dump*` directive is present; the signal is successful execution or successful compilation without leaving the guarded failure path reachable.
