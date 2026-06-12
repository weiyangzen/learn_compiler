# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-84.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses zero-initialized storage reasoning, dynamically allocated destination reasoning, constant folding of builtin length queries.

## Important APIs/Data Structures
Defined functions: `false`, `array_get_length`, `clear_array_get_length`, `calloc_get_length`, `malloc_get_length`, `vla_get_length`, `ATTR`, `array_test_length`, `clear_array_test_length`, `calloc_test_length`, `malloc_test_length`, `vla_test_length`, `main`. Important storage shapes are fixed-size character arrays; the file declares 6 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `__builtin_strlen`, `__builtin_abort`, `__builtin_printf`, `strlen`. Relevant macros: `false`, `true`, `assert`, `ATTR`.

## Control Flow
Helper routines `false, array_get_length, clear_array_get_length, calloc_get_length, malloc_get_length, vla_get_length, ATTR, array_test_length, clear_array_test_length, calloc_test_length` set up copy or comparison scenarios, and `main` drives those scenarios with concrete buffers or inputs and aborts on any mismatch. Visible control-flow features include branching that separates optimizable and non-optimizable paths, conditional expressions that vary source or destination length knowledge. Because `dg-do` is `run`, runtime buffer contents, returned pointers, and computed lengths are also checked with `abort()`.

## Dependencies
The file is self-contained aside from builtin semantics and any forward declarations written in the test itself. Additional dependencies: compiler options `-O2 -Wall`.

## Integration Points
Hooks into DejaGnu mainly through `dg-do` and option directives. Runtime assertions validate both semantic behavior and whether optimization preserved exact byte layouts or returned end pointers.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain.

## Test/Build Signals
`dg-do` mode is `run`. Compile options: `-O2 -Wall`. No explicit `scan-tree-dump*` directive is present; the signal is successful execution or successful compilation without leaving the guarded failure path reachable.
