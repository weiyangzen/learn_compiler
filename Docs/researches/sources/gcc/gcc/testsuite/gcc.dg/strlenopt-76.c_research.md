# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-76.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses `strcmp`/`strncmp` folding, copy-size propagation through `memcpy`, rewriting `strcpy` into constant or bounded copies.

## Important APIs/Data Structures
Defined functions: `lower_bound_assign_into_empty`, `lower_bound_assign_into_longest`, `lower_bound_assign_into_empty_idx_3`, `lower_bound_assign_into_longest_idx_2`, `lower_bound_memcpy_into_empty`, `lower_bound_memcpy_into_longest`, `lower_bound_memcpy_memcpy_into_empty`, `lower_bound_memcpy_memcpy_into_longest`, `memove_forward_strlen`, `memove_backward_into_empty_strlen`, `memove_backward_into_longest_strlen`, `memove_strcmp`, `main`. Important storage shapes are fixed-size character arrays; the file declares 5 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `__builtin_abort`, `__builtin_printf`, `strlen`, `strcpy`, `memcpy`, `memmove`, `strcmp`, `memset`. Relevant macros: `NOIPA`, `assert`.

## Control Flow
Helper routines `lower_bound_assign_into_empty, lower_bound_assign_into_longest, lower_bound_assign_into_empty_idx_3, lower_bound_assign_into_longest_idx_2, lower_bound_memcpy_into_empty, lower_bound_memcpy_into_longest, lower_bound_memcpy_memcpy_into_empty, lower_bound_memcpy_memcpy_into_longest, memove_forward_strlen, memove_backward_into_empty_strlen` set up copy or comparison scenarios, and `main` drives those scenarios with concrete buffers or inputs and aborts on any mismatch. Visible control-flow features include conditional expressions that vary source or destination length knowledge. Because `dg-do` is `run`, runtime buffer contents, returned pointers, and computed lengths are also checked with `abort()`.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -Wall`.

## Integration Points
Hooks into DejaGnu mainly through `dg-do` and option directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Runtime assertions validate both semantic behavior and whether optimization preserved exact byte layouts or returned end pointers.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets. Comparison-related cases guard against proving equality, inequality, or prefix relationships from insufficient length information.

## Test/Build Signals
`dg-do` mode is `run`. Compile options: `-O2 -Wall`. No explicit `scan-tree-dump*` directive is present; the signal is successful execution or successful compilation without leaving the guarded failure path reachable.
