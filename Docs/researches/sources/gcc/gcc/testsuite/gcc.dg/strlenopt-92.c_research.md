# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-92.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses `strcmp`/`strncmp` folding, rewriting `strcpy` into constant or bounded copies, zero-initialized storage reasoning, dynamically allocated destination reasoning.

## Important APIs/Data Structures
Defined functions: `copy`, `alloc_2_copy_compare`, `decl_3_copy_compare`, `main`. Named data structures: `union member`. Primary APIs and builtins: `strcpy`, `strcmp`, `malloc`, `calloc`, `free`, `abort`.

## Control Flow
Helper routines `copy, alloc_2_copy_compare, decl_3_copy_compare` set up copy or comparison scenarios, and `main` drives those scenarios with concrete buffers or inputs and aborts on any mismatch. Visible control-flow features include branching that separates optimizable and non-optimizable paths, conditional expressions that vary source or destination length knowledge. Because `dg-do` is `run`, runtime buffer contents, returned pointers, and computed lengths are also checked with `abort()`.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -Wall`.

## Integration Points
Hooks into DejaGnu mainly through `dg-do` and option directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Runtime assertions validate both semantic behavior and whether optimization preserved exact byte layouts or returned end pointers.

## Risks
Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets. Comparison-related cases guard against proving equality, inequality, or prefix relationships from insufficient length information. Allocation-sensitive cases also stress object-size and alias reasoning around fresh storage.

## Test/Build Signals
`dg-do` mode is `run`. Compile options: `-O2 -Wall`. No explicit `scan-tree-dump*` directive is present; the signal is successful execution or successful compilation without leaving the guarded failure path reachable.
