# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/keywordExpansion.mli

## Purpose
`keywordExpansion.mli` declares the pass that lowers high-level position/offset keywords inside an unparameterized grammar.

## Important APIs/data structures
The only exported API is `expand_grammar : grammar -> grammar` over `UnparameterizedSyntax.grammar`. The comment explains the semantic scope: it removes `$startpos`, `$endpos`, and the full `ofs` family early.

## Control flow
The signature implies a whole-grammar transformation pass that should run before later normalization stages. Because it returns a full grammar rather than mutating in place, callers can sequence it functionally in a pipeline.

## Dependencies
The interface depends only on `UnparameterizedSyntax`, but semantically couples to action rewriting, keyword recognition, and inlining stages.

## Integration points
This pass is the contract boundary between keyword-aware parsing stages and later grammar transformations that expect normalized actions. The `.ml` comments make `%inline` the key consumer.

## Risks
A single entry point hides a lot of semantic complexity. Any caller that skips this pass or runs it too late risks inconsistent handling of `$symbolstartpos` and `$endpos($0)` during inlining and code generation.

## Test/build signals
Build ordering is the main signal: downstream passes should assume keywords were normalized already. Regression tests should focus on grammars using `$loc`, offsets, epsilon productions, and `%inline`.
