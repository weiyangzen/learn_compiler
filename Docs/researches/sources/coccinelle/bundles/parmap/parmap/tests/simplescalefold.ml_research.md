# Research: sources/coccinelle/bundles/parmap/parmap/tests/simplescalefold.ml

## Purpose
Exercises Parmap's `parfold` API and reports crude speedup across increasing core counts.

## Important APIs/Data Structures
- `initsegm` builds the integer dataset.
- `scale_test` computes a sequential `List.fold_right (+)` baseline and compares it against `parfold ~ncores:(i*2) (+) (L l) 0 (+)`.

## Control Flow
The test measures sequential time once, then loops over a core-count range and multiple iterations, accumulating parallel timings and checking result equality.

## Dependencies
Depends on `Parmap`, `Unix.gettimeofday`, and standard integer arithmetic.

## Integration Points
Targets the fold-specific part of the Parmap API, which has stricter algebraic requirements than simple mapping.

## Risks
The test itself notes that the fold workload is too small/simple to scale meaningfully, so performance numbers are mostly sanity checks. Using `(+)` is safe here but does not probe nontrivial `concat` behavior.

## Test/Build Signals
The functional signal is absence of `"Parfold failure: result mismatch"`. Timing output provides only a rough performance indication.
