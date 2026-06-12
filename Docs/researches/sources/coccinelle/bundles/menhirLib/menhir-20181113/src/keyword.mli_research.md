# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/keyword.mli

## Purpose
`keyword.mli` publishes the type-level model for Menhir semantic-action keywords and the API for converting position keywords into generated variable names.

## Important APIs/data structures
It exposes `flavor`, `where`, `subject`, and `keyword`, plus `posvar` and `KeywordSet`. The comments are unusually important: they define which subject/where/flavor combinations are legal and document the semantics of `$symbolstart`, `$loc`, and `$endpos($0)`-style encodings.

## Control flow
The signature describes a small pipeline: lexing/parsing produces `keyword` values, later passes use `KeywordSet` to collect them, and expansion passes convert them to concrete variables through `posvar`.

## Dependencies
The interface uses `Stdcompat` and standard `Set.S` concepts only, but semantically depends on the parser/action transformation pipeline that produces and consumes these keywords.

## Integration points
This file is the compatibility contract for `keywordExpansion.ml`, action rewriting, and any future pass that wants to recognize position-based semantic references. The documented conventions around `Before` and location keywords are integration-critical.

## Risks
The `.mli` embeds semantic invariants that the type system does not enforce. Clients can construct invalid combinations unless they follow the documented rules, so breakage would show up at runtime or through assertions in the implementation.

## Test/build signals
The strongest signal is interface commentary: it doubles as the behavioral spec. Successful compilation of expansion and action-rewriting modules indicates the keyword representation remains stable.
