# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/LinearizedArray.mli

## Purpose
Defines the public interface for flattened row-major arrays.

## Important APIs/data structures
Exposes the concrete pair type `'a t` and operations for random access, mutation, and row reconstruction, including the accessor-based variants for encoded storage.

## Control flow
The signature highlights two usage modes: direct array access and indirect access through supplied getter functions.

## Dependencies
None beyond ordinary arrays and lists.

## Integration points
Supports table-decoding code such as `InspectionTableInterpreter.ml` while remaining reusable for ordinary flattening tasks.

## Risks
Because the pair representation is public, callers can depend on layout details and make future abstraction difficult.

## Test/build signals
Correctness in packed-table readers is the strongest indirect signal.
