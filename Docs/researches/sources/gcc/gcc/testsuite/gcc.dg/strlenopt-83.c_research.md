# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-83.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses rewriting `strcpy` into constant or bounded copies, zero-initialized storage reasoning, dynamically allocated destination reasoning, stack-allocation object-size reasoning. Source comments document expected transform boundaries such as The following isn't handled yet: n4 = __builtin_strlen (p_p14);; Do not store into *P to verify that strlen knows it's zero.. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `__attribute__`, `elim_strlen_of_consecutive_strcpy_in_alloca`, `elim_strlen_of_consecutive_strcpy_in_vla`, `elim_strlen_of_consecutive_strcpy_in_malloc`, `elim_strlen_of_consecutive_strcpy_in_calloc`. Important storage shapes are fixed-size character arrays; the file declares 1 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `__builtin_strlen`, `__builtin_strcpy`, `__builtin_abort`, `strlen`, `abort`.

## Control Flow
The translation unit is organized as helper-style test functions such as `__attribute__, elim_strlen_of_consecutive_strcpy_in_alloca, elim_strlen_of_consecutive_strcpy_in_vla, elim_strlen_of_consecutive_strcpy_in_malloc, elim_strlen_of_consecutive_strcpy_in_calloc` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include branching that separates optimizable and non-optimizable paths. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -Wall -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. The embedded comments highlight sensitive boundaries such as The following isn't handled yet: n4 = __builtin_strlen (p_p14);; Do not store into *P to verify that strlen knows it's zero..

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -Wall -fdump-tree-optimized`. Verification directives: expects `abort` to be absent from `optimized`.
