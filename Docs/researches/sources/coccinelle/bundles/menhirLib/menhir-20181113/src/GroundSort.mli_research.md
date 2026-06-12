# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/GroundSort.mli

## Purpose
Defines the public sort abstraction exported by `GroundSort.ml`.

## Important APIs/data structures
Exports the `sort` type and the two operations `star` and `domain`.

## Control flow
No executable control flow appears here; the signature communicates that clients can construct or inspect sorts only through the public type and helpers.

## Dependencies
None.

## Integration points
Acts as a stable boundary for sort-aware modules elsewhere in Menhir.

## Risks
Because the type is public, future representation changes would be source-breaking.

## Test/build signals
Type-checking and downstream compatibility are the only signals.
