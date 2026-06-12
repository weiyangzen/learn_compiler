# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/grammarFunctor.mli

## Purpose
Specifies the full public contract of Menhir’s grammar functor: internal symbol/production representations, analysis queries, precedence services, and diagnostics.

## Important APIs/Data Structures
- `Make(G)` expects `grammar` plus a `verbose` flag.
- Exposes modules for nonterminals, terminals, symbols, productions, maps/sets, analysis, precedence, and `%on_error_reduce`.
- Publishes `grammar_uses_error_token`, `diagnostics`, and extensive helper queries like `Production.iternt`, `Analysis.first_prod_lookahead`, `Precedence.shift_reduce`, and `OnErrorReduce.preferable`.

## Control Flow
The signature itself is static, but it shows that functor application yields both indexed grammar data and derived analyses, not just a thin wrapper over the AST.

## Dependencies
Public types mention `UnparameterizedSyntax`, `Stretch`, `Syntax`, `Positions`, `GMap`, `GSet`, and Menhir-specific map/set modules.

## Integration Points
Downstream modules import this signature through `Grammar`, depending on it for every major grammar and automaton query.

## Risks
The interface surface is very large, so implementation changes are tightly constrained. Many invariants, such as unsafe index conversions or start-production handling, are documented but not enforced by the types.

## Test/Build Signals
Signature conformance is a strong build-time check. Real validation comes from the large set of downstream modules that compile against and execute this API.
