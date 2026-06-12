# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/cmly_read.mli

## Purpose
This interface exposes the `.cmly` reader as a filename-parameterized functor returning a grammar-inspection module.

## Important APIs/Data Structures
- `exception Error of string` is the read failure channel.
- `module Read (X : sig val filename : string end) : Cmly_api.GRAMMAR` is the single public API.

## Control Flow
Callers instantiate `Read` with a filename; if loading succeeds, they get a module view of the grammar, otherwise instantiation raises `Error`.

## Dependencies
It depends on `Cmly_api.GRAMMAR`.

## Integration Points
This is the public SDK entry point for reading Menhir `.cmly` snapshots.

## Risks
Because file loading happens during functor application, errors arise at module-instantiation time rather than through an explicit runtime function result.

## Test/Build Signals
Integration tests should instantiate the functor on valid and invalid files and verify both API availability and informative error messages.
