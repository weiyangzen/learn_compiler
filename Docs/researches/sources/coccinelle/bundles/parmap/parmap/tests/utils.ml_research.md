# Research: sources/coccinelle/bundles/parmap/parmap/tests/utils.ml

## Purpose
Provides reusable timing and result-comparison helpers used by Parmap's executable test programs.

## Important APIs/Data Structures
- `scale_test` validates `parmap` results on `sequence` inputs.
- `array_scale_test` validates `array_parmap`.
- `array_float_scale_test` validates `array_float_parmap`.
- Optional parameters cover `init`, ordering expectations, `step`, `chunksize`, and `keeporder`.

## Control Flow
Each helper computes a sequential baseline, then sweeps a core-count range and repeated iterations, timing the parallel call and comparing outputs. When results differ, it distinguishes value mismatches from mere ordering differences.

## Dependencies
Depends on `Parmap`, `Unix.gettimeofday`, and standard list/array operations.

## Integration Points
Centralizes common test logic so the individual test scripts can focus on workload selection and scenario enumeration instead of benchmarking boilerplate.

## Risks
The array comparison logic uses in-place `Array.sort`, which mutates arrays when diagnosing order issues. Output-based warnings require human attention and are less strict than assertion frameworks.

## Test/Build Signals
These helpers are themselves the mechanism producing test/build signals for the surrounding scripts: elapsed times, speedups, and explicit mismatch/order warnings.
