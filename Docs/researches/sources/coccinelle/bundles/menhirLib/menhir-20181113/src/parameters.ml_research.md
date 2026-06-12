# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/parameters.ml

## Purpose
`parameters.ml` implements utilities for Menhir parameterized grammar symbols, including construction/deconstruction, traversal, occurrence checks, equality, hashing, and pretty-printing.

## Important APIs/data structures
`type t = parameter` aliases the syntax-level parameter type. Core operations are `app`, `unapp`, `unvar`, `map`, `fold`, `identifiers`, `occurs`, `occurs_shallow`, `occurs_deep`, `equal`, `hash`, `position`, `with_pos`, and `print`.

## Control flow
Most functions recurse over the `parameter` tree, handling `ParameterVar` and `ParameterApp`. `ParameterAnonymous` is treated as an impossible case because anonymous rules are expected to be eliminated early; many functions enforce that with `assert false`. `identifiers` folds parameter occurrences into a `StringMap`, and occurrence checks distinguish shallow head occurrence from nested-argument occurrence.

## Dependencies
It depends on `Syntax`, `Positions`, and `Misc.separated_list_to_string`.

## Integration points
`partialGrammar.ml`, `newRuleSyntax.ml`, parser utilities, and later validation logic use this module to analyze parameterized nonterminal references consistently.

## Risks
The implementation leans heavily on the phase invariant that anonymous parameters have already been removed. Violating that ordering would turn normal input into assertion failures. Equality and hashing are also intentionally shallow in some places, using only head identifiers for hashes.

## Test/build signals
Good regression coverage includes nested parameter applications, positional metadata preservation, and passes that eliminate `ParameterAnonymous` before these helpers run.
