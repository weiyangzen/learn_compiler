# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-bitfield-write-3.c

## Purpose
This GCC vector testsuite file exercises bitfield store vectorization in `tree-vect`.

## Important APIs/data structures
Defined functions: main. Key data structures: structs s. Compile-time parameters come from macros such as N. Builtin hooks used by the test include __builtin_memset. Attributes affecting code generation include noipa. `tree-vect.h` supplies `check_vect()` and the target-capability scaffolding used across GCC vector tests.

## Control flow
Execution centers on main. The file contains 2 `for` loops; representative headers are int i = 0; i < n; ++i, unsigned i = 0; i < N; ++i. There are 1 explicit conditional branch, which is relevant to if-conversion and masked-operation coverage. Scalar validation loops are fenced with `#pragma GCC novector` so correctness checks do not interfere with the loop being measured. Runnable cases call `check_vect()` before executing the hot loop so unsupported targets are filtered out consistently.

## Dependencies
Direct includes: <stdarg.h>, "tree-vect.h". Target prerequisites: vect_int, vect_long_long. Compilation depends on test harness options such as -fdump-tree-optimized-details-blocks.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for bitfield store vectorization. Non-trivial helper call sites include abort, check_vect, __builtin_memset. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Pointer alias reasoning matters here, so conservative dependence analysis can change the expected optimization outcome. Bitfield lowering can differ by target endianness and mode width, making these tests sensitive to extraction/store expansion bugs. Pattern-recognition coverage depends on middle-end canonicalization; small GIMPLE changes can invalidate dump-based expectations.

## Test/build signals
Primary harness mode is `run`. Runtime validation is present via `check_vect()` plus explicit array/value checks. The file includes scalar-only verification loops to keep correctness checks separate from optimization evidence.
