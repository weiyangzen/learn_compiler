# Research: sources/coccinelle/bundles/parmap/parmap/tests/simplescale.ml

## Purpose
Broad regression and scalability test program for Parmap covering corner cases, ordering behavior, core-count edge cases, and integer/float list/array workloads.

## Important APIs/Data Structures
- Work generators `initsegm`, `compute`, and `fcompute`.
- Calls to `parmap`, `pariter`, and helper `scale_test`.
- Debug toggling with `Parmap.debugging true/false`.

## Control Flow
The script first checks empty inputs and stack-safety, then exercises too-many-cores and zero-core scenarios, and finally runs a series of scale tests across list/array and int/float inputs with varying `chunksize` and ordering flags.

## Dependencies
Depends on `Parmap` and `Utils`.

## Integration Points
This is the most coverage-oriented Parmap test among the listed files and acts as a functional smoke test for many public API combinations.

## Risks
It prints warnings instead of integrating with a formal assertion framework, so failures may be easy to miss in noisy output. Some expectations are observational, such as process-count behavior under debugging.

## Test/Build Signals
The strongest signals are absence of exceptions, preservation of expected results/order when requested, and explicit warning output when mismatches occur.
