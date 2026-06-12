# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-81.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses copy-size propagation through `memcpy`, constant folding of builtin length queries.

## Important APIs/Data Structures
Defined functions: `__attribute__`, `init`, `fail`, `test_global_cpy_4`, `test_global_cpy_10`, `test_global_cpy_11`, `test_global_cpy_20`, `test_local_cpy_4`, `test_local_cpy_10`, `test_local_cpy_11`, `test_local_cpy_20`, `test_global_length_eq`, `test_global_length_gt`, `main`. Important storage shapes are fixed-size character arrays; the file declares 5 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `__builtin_strlen`, `__builtin_abort`, `__builtin_printf`, `strlen`. Relevant macros: `NOIPA`, `CONCAT`, `CAT`, `ELIM`, `TEST`.

## Control Flow
Helper routines `__attribute__, init, fail, test_global_cpy_4, test_global_cpy_10, test_global_cpy_11, test_global_cpy_20, test_local_cpy_4, test_local_cpy_10, test_local_cpy_11` set up copy or comparison scenarios, and `main` drives those scenarios with concrete buffers or inputs and aborts on any mismatch. Visible control-flow features include `while` loops used to iterate over length-sensitive behavior, branching that separates optimizable and non-optimizable paths. Because `dg-do` is `run`, runtime buffer contents, returned pointers, and computed lengths are also checked with `abort()`.

## Dependencies
The file is self-contained aside from builtin semantics and any forward declarations written in the test itself. Additional dependencies: compiler options `-O2 -Wall -Wno-unused-local-typedefs`.

## Integration Points
Hooks into DejaGnu mainly through `dg-do` and option directives. Runtime assertions validate both semantic behavior and whether optimization preserved exact byte layouts or returned end pointers.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain.

## Test/Build Signals
`dg-do` mode is `run`. Compile options: `-O2 -Wall -Wno-unused-local-typedefs`. No explicit `scan-tree-dump*` directive is present; the signal is successful execution or successful compilation without leaving the guarded failure path reachable.
