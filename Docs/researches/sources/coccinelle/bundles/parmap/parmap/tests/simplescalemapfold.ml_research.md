# Research: sources/coccinelle/bundles/parmap/parmap/tests/simplescalemapfold.ml

## Purpose
Exercises Parmap's `parmapfold` combinator on a heavier mapped workload and reports speedups across core counts.

## Important APIs/Data Structures
- `compute` is the synthetic CPU-heavy map function.
- `scale_test` compares sequential `List.map` followed by `List.fold_right` against `parmapfold ~chunksize:100`.

## Control Flow
The script builds a fixed input list, times sequential execution, then iterates over process counts and repeated runs while checking that each parallel result matches the sequential baseline.

## Dependencies
Depends on `Parmap` and `Unix.gettimeofday`.

## Integration Points
This test specifically validates the combined map+fold API and the code path that merges partial fold results using a user-supplied `concat`.

## Risks
Correctness still depends on associative/commutative operators, but the test uses integer addition where that assumption holds. It is timing-heavy and not structured as a unit-test suite.

## Test/Build Signals
The key signal is absence of `"Parmap failure: result mismatch"`. Reported speedups help spot gross regressions in the parallel implementation.
