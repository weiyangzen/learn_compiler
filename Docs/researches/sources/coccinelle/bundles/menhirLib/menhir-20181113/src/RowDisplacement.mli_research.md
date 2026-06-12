# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/RowDisplacement.mli

## Purpose
Defines the public interface for sparse-table compression by row displacement.

## Important APIs/data structures
Exports the concrete `'a table` type and the operations `compress`, `get`, and `getget`.

## Control flow
The signature highlights a two-phase lifecycle: compress a dense matrix, then read only significant cells through the compressed representation.

## Dependencies
No explicit dependencies in the interface.

## Integration points
Appropriate for parser-table generators and decoders that want compact storage plus accessor-based reading.

## Risks
The interface documents, but cannot enforce, the precondition that `get` only be used on significant cells.

## Test/build signals
Correct consumer behavior on compressed tables is the main signal.
