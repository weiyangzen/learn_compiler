# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-66.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses `strcmp`/`strncmp` folding, copy-size propagation through `memcpy`, rewriting `strcpy` into constant or bounded copies.

## Important APIs/Data Structures
Defined functions: `A`, `test_strcmp`, `test_strncmp`, `test_strncmp_a4_cond_s5_s2_2`, `test_strncmp_a4_cond_a5_s2_5`, `test_strncmp_a4_cond_a5_a3_n`, `main`. Important storage shapes are fixed-size character arrays; the file declares 5 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `__builtin_abort`, `__builtin_printf`, `strcpy`, `memcpy`, `strcmp`, `strncmp`. Relevant macros: `A`.

## Control Flow
Helper routines `A, test_strcmp, test_strncmp, test_strncmp_a4_cond_s5_s2_2, test_strncmp_a4_cond_a5_s2_5, test_strncmp_a4_cond_a5_a3_n` set up copy or comparison scenarios, and `main` drives those scenarios with concrete buffers or inputs and aborts on any mismatch. Visible control-flow features include bounded `for` loops over evolving string state, conditional expressions that vary source or destination length knowledge. Because `dg-do` is `run`, runtime buffer contents, returned pointers, and computed lengths are also checked with `abort()`.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -Wall`.

## Integration Points
Hooks into DejaGnu mainly through `dg-do` and option directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Runtime assertions validate both semantic behavior and whether optimization preserved exact byte layouts or returned end pointers.

## Risks
Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets. Comparison-related cases guard against proving equality, inequality, or prefix relationships from insufficient length information.

## Test/Build Signals
`dg-do` mode is `run`. Compile options: `-O2 -Wall`. No explicit `scan-tree-dump*` directive is present; the signal is successful execution or successful compilation without leaving the guarded failure path reachable.
