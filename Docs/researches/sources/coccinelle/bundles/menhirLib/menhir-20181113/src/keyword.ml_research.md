# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/keyword.ml

## Purpose
`keyword.ml` defines the internal representation of semantic-action keywords such as position, offset, location, and `SyntaxError`, then maps each position keyword to the variable name used after macro expansion.

## Important APIs/data structures
The core enums are `flavor` (`Offset`, `Position`, `Location`), `where` (`SymbolStart`, `Start`, `End`), `subject` (`Before`, `Left`, `RightNamed of string`), and `keyword = Position ... | SyntaxError`. `posvar` is the main API; it encodes Menhir’s naming convention for generated variables like `_startpos_x_` or `_sloc`. `KeywordSet` wraps `Set.Make` and adds a structural `map`.

## Control flow
This module is mostly pure normalization logic. `where`, `subject`, and `flavor` convert enum fragments to string segments; `posvar` combines them and handles special cases for location keywords. `KeywordSet.map` folds over the set to build a transformed set.

## Dependencies
It depends on `Stdcompat` for compatibility shims and the standard `Set` functor.

## Integration points
`keywordExpansion.ml` uses `posvar` to name generated bindings consistently. Action-renaming and inlining code depend on the exact subject/where/flavor representation when rewriting semantic actions. The keyword set abstraction also supports repeated expansion passes.

## Risks
`posvar` contains assertion-backed illegal combinations, so any new keyword shape must be coordinated with expansion code. Because generated variable names become part of transformed semantic actions, naming changes can silently break downstream rewriting assumptions.

## Test/build signals
There are no direct tests here; reliability is inferred from successful keyword expansion, inlining, and code generation. The explicit comments about valid combinations are useful specification checkpoints.
