# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/invariant.mli

## Purpose
Defines the published automaton-invariant API used by Menhir back-ends and error tooling.

## Important APIs/Data Structures
- Abstract stack descriptor `word`.
- Stack queries `stack`, `prodstack`, `gotostack`, `fold`, `fold_top`, `print`.
- Error-rewind types `instruction` and `state`, plus `rewind`.
- Representation and position queries `represented`, `startp`, `endp`.
- Error/misc queries `errorpeeker`, `universal`.

## Control Flow
The signature makes clear that callers consume precomputed global invariants rather than parameterizing or rerunning analyses themselves.

## Dependencies
Public types expose `Grammar.Symbol`, `Grammar.Lr1.node`, `Grammar.Production.index`, and `Grammar.Nonterminal.t`.

## Integration Points
This is the contract relied on by back-ends, especially for stack layout and error-handling code generation.

## Risks
The abstract `word` type hides substantial complexity, so callers must trust the semantics described in comments. The API also exposes “never call if production is never reduced” as a documented precondition rather than a typed restriction.

## Test/Build Signals
Signature/implementation consistency is compile-checked; runtime confidence comes from generated parser behavior and diagnostics that depend on stack-shape analysis.
