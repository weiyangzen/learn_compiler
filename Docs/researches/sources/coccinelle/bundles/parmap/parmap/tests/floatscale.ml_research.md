# Research: sources/coccinelle/bundles/parmap/parmap/tests/floatscale.ml

## Purpose
Benchmark-style test driver comparing generic Parmap, array-specialized Parmap, and float-array-specialized Parmap on a large floating-point workload.

## Important APIs/Data Structures
- Environment-driven parameters for iterations, data size, process count, ordering, and chunk size.
- Input array `xs` and compute function `cos (sqrt x)`.
- Calls `scale_test`, `array_scale_test`, and `array_float_scale_test` from `Utils`.

## Control Flow
The file builds a large float array, then sequentially runs three test scenarios while printing labels and delegating timing/result validation to helper routines.

## Dependencies
Depends on `Parmap`, `Utils`, `Unix.getenv`, and floating-point math functions.

## Integration Points
Exercises the performance-sensitive part of Parmap's API, especially the shared-buffer float specialization documented in `parmap.mli`.

## Risks
It is benchmark-like rather than deterministic unit testing, so timing variance is expected. Large defaults can stress memory and CPU on constrained environments.

## Test/Build Signals
Successful completion with matching checksums/results across the three variants is the main validation signal. It also provides coarse performance comparison output.
