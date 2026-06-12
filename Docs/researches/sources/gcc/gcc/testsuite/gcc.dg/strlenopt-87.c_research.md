# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-87.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses `strcmp`/`strncmp` folding.

## Important APIs/Data Structures
Defined functions: `__attribute__`, `test_a2_s`, `test_a2_a3`, `test_a3_a2`, `test_s_a2`, `test_a2_s_1`, `test_a2_a3_1`, `test_a3_a2_1`, `test_s_a2_1`, `test_a2_s_2`, `test_a2_a3_2`, `test_a3_a2_2`, `test_s_a2_2`, `main`. Important storage shapes are fixed-size character arrays; the file declares 1 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `strlen`, `strcmp`, `abort`.

## Control Flow
Helper routines `__attribute__, test_a2_s, test_a2_a3, test_a3_a2, test_s_a2, test_a2_s_1, test_a2_a3_1, test_a3_a2_1, test_s_a2_1, test_a2_s_2` set up copy or comparison scenarios, and `main` drives those scenarios with concrete buffers or inputs and aborts on any mismatch. Visible control-flow features include branching that separates optimizable and non-optimizable paths, conditional expressions that vary source or destination length knowledge. Because `dg-do` is `run`, runtime buffer contents, returned pointers, and computed lengths are also checked with `abort()`.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -Wall`.

## Integration Points
Hooks into DejaGnu mainly through `dg-do` and option directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Runtime assertions validate both semantic behavior and whether optimization preserved exact byte layouts or returned end pointers.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Comparison-related cases guard against proving equality, inequality, or prefix relationships from insufficient length information.

## Test/Build Signals
`dg-do` mode is `run`. Compile options: `-O2 -Wall`. No explicit `scan-tree-dump*` directive is present; the signal is successful execution or successful compilation without leaving the guarded failure path reachable.
