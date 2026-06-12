# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/partialGrammar.mli

## Purpose
`partialGrammar.mli` exposes the assembly step that turns a list of `partial_grammar` values into one validated parameterized `grammar`.

## Important APIs/data structures
The only API is `join_partial_grammars : partial_grammar list -> grammar` in terms of `Syntax`.

## Control flow
The interface implies a whole-program merge pass over all parsed grammar units. Because it accepts a list, it is the stage where inter-file symbol resolution and split-definition merging become possible.

## Dependencies
It depends on `Syntax`.

## Integration points
This is the main handoff from parsing/front-end accumulation into semantic grammar processing. Every later parameterized-grammar pass relies on the invariants established here.

## Risks
The single function hides a large amount of semantic work: renaming, merge policy, and validation. Callers cannot partially apply or bypass subchecks through the interface.

## Test/build signals
Multi-file grammar builds and any diagnostics about symbol resolution or definition merging are direct validation signals for this contract.
