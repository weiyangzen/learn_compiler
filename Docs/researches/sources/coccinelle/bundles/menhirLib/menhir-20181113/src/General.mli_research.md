# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/General.mli

## Purpose
Publishes the lightweight utility surface from `General.ml`.

## Important APIs/data structures
Exports list helpers (`take`, `drop`, `uniq`, `weed`) and the lazy stream representation plus `length` and `foldr`.

## Control flow
No implementation logic is present, but the signature tells callers that streams are lazy and that list helpers are nonexceptional, total functions on ordinary lists.

## Dependencies
No Menhir-specific dependencies.

## Integration points
Used by `Engine.ml` and any other code that wants Menhir's small utility layer without opening implementation details.

## Risks
Because the stream type is concrete in the interface, changes to its representation would be breaking.

## Test/build signals
Interface compatibility is the only signal here; behavior is defined in `General.ml`.
