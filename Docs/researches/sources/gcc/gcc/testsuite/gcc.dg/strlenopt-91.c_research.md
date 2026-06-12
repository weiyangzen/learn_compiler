# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-91.c

## Purpose
Exercises GCC's `-foptimize-strlen` pass on a focused string-handling pattern. The scenario stresses rewriting `strcpy` into constant or bounded copies, zero-initialized storage reasoning, dynamically allocated destination reasoning, stack-allocation object-size reasoning. Source comments document expected transform boundaries such as Verify fix for PR tree-optimization/92412.. The observable result is the optimized or strlen-pass dump rather than runtime output.

## Important APIs/Data Structures
Defined functions: `alloca_test_local`, `alloca_test_extern_const`, `alloca_test_static`, `calloc_test_local`, `calloc_test_extern_const`, `calloc_test_static`, `malloc_test_local`, `malloc_test_extern_const`, `malloc_test_static`, `vla_test_local`, `vla_test_extern_const`, `vla_test_static`. Important storage shapes are fixed-size character arrays; the file declares 7 such array object(s) or members to give the pass concrete bounds. Primary APIs and builtins: `__builtin_strlen`, `__builtin_strcpy`, `__builtin_abort`, `malloc`, `calloc`, `alloca`, `abort`. Relevant macros: `T`, `T`.

## Control Flow
The translation unit is organized as helper-style test functions such as `alloca_test_local, alloca_test_extern_const, alloca_test_static, calloc_test_local, calloc_test_extern_const, calloc_test_static, malloc_test_local, malloc_test_extern_const, malloc_test_static, vla_test_local` and relies on optimizer dumps instead of a runtime driver. Visible control-flow features include `while` loops used to iterate over length-sensitive behavior, branching that separates optimizable and non-optimizable paths. Because `dg-do` is `compile`, correctness is determined by dump contents and successful compilation.

## Dependencies
The file is self-contained aside from builtin semantics and any forward declarations written in the test itself. Additional dependencies: compiler options `-O2 -Wall -fdump-tree-optimized`.

## Integration Points
Hooks into DejaGnu through `optimized` dump inspection directives. Final dump checks constrain which calls survive, how often patterns appear, or which optimized returns remain visible after the pass.

## Risks
Allocation-sensitive cases also stress object-size and alias reasoning around fresh storage. The embedded comments highlight sensitive boundaries such as Verify fix for PR tree-optimization/92412..

## Test/Build Signals
`dg-do` mode is `compile`. Compile options: `-O2 -Wall -fdump-tree-optimized`. Verification directives: expects `abort` to be absent from `optimized`.
