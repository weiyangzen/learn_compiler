# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-bool-4.c

## Purpose
This GCC vector testsuite file exercises boolean lane handling in `tree-vect`.

## Important APIs/data structures
Defined functions: main. Builtin hooks used by the test include __builtin_memcmp. Attributes affecting code generation include noipa. `tree-vect.h` supplies `check_vect()` and the target-capability scaffolding used across GCC vector tests.

## Control flow
Execution centers on main. The file contains 2 `for` loops; representative headers are unsigned int i = 0; i < n; i++, int i = 0; i < 128; ++i. There are 1 explicit conditional branch, which is relevant to if-conversion and masked-operation coverage. Scalar validation loops are fenced with `#pragma GCC novector` so correctness checks do not interfere with the loop being measured. Runnable cases call `check_vect()` before executing the hot loop so unsupported targets are filtered out consistently.

## Dependencies
Direct includes: "tree-vect.h".

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for boolean lane handling. Non-trivial helper call sites include negate, check_vect, __builtin_memcmp, abort. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
Pointer alias reasoning matters here, so conservative dependence analysis can change the expected optimization outcome. Pattern-recognition coverage depends on middle-end canonicalization; small GIMPLE changes can invalidate dump-based expectations.

## Test/build signals
Primary harness mode is `compile`. Runtime validation is present via `check_vect()` plus explicit array/value checks. The file includes scalar-only verification loops to keep correctness checks separate from optimization evidence.
