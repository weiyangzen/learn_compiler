# Research: sources/coccinelle/bundles/parmap/parmap/tests/simplescale_array.ml

## Purpose
Focuses on array-oriented Parmap paths, including generic array mapping, float-array specialization, and keep-order/chunksize combinations.

## Important APIs/Data Structures
- Compute functions `compute` and `fcompute`.
- Calls `array_scale_test`, `array_float_scale_test`, and generic `scale_test` on `A`-wrapped arrays.

## Control Flow
The script runs several array test variants in sequence, comparing specialized and generic paths under default scheduling and chunked scheduling with/without order preservation.

## Dependencies
Depends on `Parmap` and `Utils`.

## Integration Points
Complements `simplescale.ml` by concentrating on array-returning APIs and the float-array fast path.

## Risks
Like the other test scripts, it is output-driven rather than framework-asserted. Large default arrays make it more of a workload test than a fast unit test.

## Test/Build Signals
Correctness is signaled by matching sequential and parallel results reported by `Utils` helpers. The specialized float-array path is directly exercised.
