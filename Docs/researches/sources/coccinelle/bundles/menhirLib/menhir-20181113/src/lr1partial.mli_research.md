# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/lr1partial.mli

## Purpose
`lr1partial.mli` defines the diagnostic API for extracting a canonical LR(1) witness path that explains a merged-automaton conflict.

## Important APIs/data structures
It exposes `Oops` and the functor `Run(X)` where `X.tokens` selects relevant lookahead tokens and `X.goal` names the merged LR(1) state of interest. The result exposes `source : Item.t`, `path : Symbol.t array`, `goal : Lr0.concretelr1state`, and an arbitrary conflicting `token`.

## Control flow
The interface implies a single-shot search: instantiate the functor with a goal state and token subset, then read off the canonical source item, transition path, resulting canonical state, and one representative conflict token.

## Dependencies
It depends on `Grammar`, `Lr1`, `Lr0`, `Item`, and symbol/token abstractions.

## Integration points
Conflict explanation tooling can use this API to connect user-visible merged conflicts back to canonical LR(1) evidence. The split between `source`, `path`, and `goal` is tailored for explanation output.

## Risks
The documented `Oops` behavior is significant: callers must be prepared for missing witnesses instead of assuming total success. The functor is specialized and tightly coupled to merged-automaton semantics.

## Test/build signals
The interface comment already identifies pathological cases worth regression coverage, especially conflicts altered by precedence-based shift suppression.
