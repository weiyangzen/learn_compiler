# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-75.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses copy-size propagation through `memcpy`, rewriting `strcpy` into constant or bounded copies, rewriting concatenation chains. Source comments document expected transform boundaries such as Same as above but with strcpy/strcat.; Same as above but using a memcpy of a power-of-two size that gets (on some targets) transformed into a single MEM_REF assignment..

## Important APIs/Data Structures
Defined functions: `test_memcpy_same_length`, `test_strcpy_strcat_same_length`, `test_assign_same_length`, `test_memcpy_lengthen`, `test_strcpy_strcat_lengthen`, `test_assign_lengthen`, `test_memcpy_shorten`, `test_strcpy_strcat_shorten`, `test_assign_shorten`, `main`. Important storage shapes are fixed-size character arrays; the file declares 2 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `strlen`, `strcpy`, `strcat`, `memcpy`, `abort`. Relevant macros: `NOIPA`.

## Control Flow
Helper routines `test_memcpy_same_length, test_strcpy_strcat_same_length, test_assign_same_length, test_memcpy_lengthen, test_strcpy_strcat_lengthen, test_assign_lengthen, test_memcpy_shorten, test_strcpy_strcat_shorten, test_assign_shorten` set up copy or comparison scenarios, and `main` drives those scenarios with concrete buffers or inputs and aborts on any mismatch. Visible control-flow features include branching that separates optimizable and non-optimizable paths, conditional expressions that vary source or destination length knowledge. Because `dg-do` is `run`, runtime buffer contents, returned pointers, and computed lengths are also checked with `abort()`.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -Wall`.

## Integration Points
Hooks into DejaGnu mainly through `dg-do` and option directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Runtime assertions validate both semantic behavior and whether optimization preserved exact byte layouts or returned end pointers.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets. The embedded comments highlight sensitive boundaries such as Same as above but with strcpy/strcat.; Same as above but using a memcpy of a power-of-two size that gets (on some targets) transformed into a single MEM_REF assignment..

## Test/Build Signals
`dg-do` mode is `run`. Compile options: `-O2 -Wall`. No explicit `scan-tree-dump*` directive is present; the signal is successful execution or successful compilation without leaving the guarded failure path reachable.
