# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-69.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses `strcmp`/`strncmp` folding, rewriting `strcpy` into constant or bounded copies. Source comments document expected transform boundaries such as Verify that comparison of string literals with arrays with unknown content but size that prevents them from comparing equal is folded to a constant.; Verify that the equality of empty strings is folded.. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `test_array_lit`, `test_memarray_lit`, `test_empty_string`, `test_array_copy`, `test_array_bounded`, `test_array_copy_bounded`. Named data structures: `struct S`. Primary APIs and builtins: `__builtin_abort`, `__builtin_printf`, `strlen`, `strcpy`, `strcmp`, `strncmp`, `memset`, `abort`. Relevant macros: `A`.

## Control Flow
The translation unit is organized as helper-style test functions such as `test_array_lit, test_memarray_lit, test_empty_string, test_array_copy, test_array_bounded, test_array_copy_bounded` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include branching that separates optimizable and non-optimizable paths, conditional expressions that vary source or destination length knowledge. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
Direct includes: `strlenopt.h`. Additional dependencies: compiler options `-O2 -Wall -Wno-string-compare -fdump-tree-optimized -ftrack-macro-expansion=0`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Including `strlenopt.h` keeps the scenario tied to GCC builtins instead of host header implementations. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
One failure mode is eliminating `strlen` or `strchr(..., 0)` too aggressively when intervening stores, aliasing, or control flow still make the terminator uncertain. Another is propagating copy lengths or end pointers incorrectly, which can change surviving calls, buffer contents, or returned offsets. Comparison-related cases guard against proving equality, inequality, or prefix relationships from insufficient length information. The embedded comments highlight sensitive boundaries such as Verify that comparison of string literals with arrays with unknown content but size that prevents them from comparing equal is folded to a constant.; Verify that the equality of empty strings is folded..

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -Wall -Wno-string-compare -fdump-tree-optimized -ftrack-macro-expansion=0`. Verification directives: expects `abort|strcmp|strncmp` to be absent from `optimized`.
