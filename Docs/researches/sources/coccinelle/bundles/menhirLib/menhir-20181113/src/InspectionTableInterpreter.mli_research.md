# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/InspectionTableInterpreter.mli

## Purpose
Publishes the two public functors needed to support inspection in generated table parsers.

## Important APIs/data structures
`Symbols` constructs `IncrementalEngine.SYMBOLS` over generated terminal and nonterminal GADTs. `Make` constructs an `IncrementalEngine.INSPECTION` implementation given parser tables, inspection tables, engine tables, and the engine environment type.

## Control flow
There is no executable logic here; the signature defines how parser generation stitches symbol types, table decoders, and engine environments together.

## Dependencies
Depends on `IncrementalEngine`, `InspectionTableFormat`, `TableFormat`, and `EngineTypes`.

## Integration points
Generated parsers instantiate these functors in `--table` mode to expose introspection and safe feeding APIs to clients.

## Risks
The interface is highly parametric, so many representation mismatches are only caught when applying the functor to generated tables.

## Test/build signals
Functor application during parser generation is the core signal. Any mismatch in state, production, or symbol representation will cause compile-time or early runtime failure.
