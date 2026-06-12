# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/PackedIntArray.mli

## Purpose
Defines the public compact-integer-array abstraction.

## Important APIs/data structures
Exports the concrete `t = int * string` representation and operations `pack`, `get`, `get1`, and `unflatten1`.

## Control flow
The interface shows the two primary use cases: whole-array packing and specialized reading of packed bitmaps.

## Dependencies
Uses only primitive types in the signature.

## Integration points
Generated parser tables and inspection logic depend on this representation remaining stable.

## Risks
Because the representation is public, downstream code may rely on layout details, making internal evolution harder.

## Test/build signals
Successful decoding in inspection-enabled parsers is the practical signal.
