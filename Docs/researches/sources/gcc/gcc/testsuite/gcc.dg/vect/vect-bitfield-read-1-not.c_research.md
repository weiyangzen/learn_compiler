# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-bitfield-read-1-not.c

## Purpose
This GCC vector testsuite file exercises bitfield load vectorization in `tree-vect`.

## Important APIs/data structures
Defined functions: main. Key data structures: structs s. Compile-time parameters come from macros such as N, RES. Attributes affecting code generation include noipa. `tree-vect.h` supplies `check_vect()` and the target-capability scaffolding used across GCC vector tests.

## Control flow
Execution centers on main. The file contains 1 `for` loop; representative headers are int i = 0; i < n; ++i. There are 1 explicit conditional branch, which is relevant to if-conversion and masked-operation coverage. It contains 2 `break` statements, so the vectorizer must preserve early-exit semantics. Runnable cases call `check_vect()` before executing the hot loop so unsupported targets are filtered out consistently.

## Dependencies
Direct includes: <stdarg.h>, "tree-vect.h". Target prerequisites: vect_shift, vect_long_long.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for bitfield load vectorization. Non-trivial helper call sites include abort, check_vect. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Pointer alias reasoning matters here, so conservative dependence analysis can change the expected optimization outcome. Early-exit semantics are fragile because vector code must preserve the first-terminating iteration. Bitfield lowering can differ by target endianness and mode width, making these tests sensitive to extraction/store expansion bugs.

## Test/build signals
Primary harness mode is `run`. Runtime validation is present via `check_vect()` plus explicit array/value checks.
