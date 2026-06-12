# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/lr1partial.ml

## Purpose
`lr1partial.ml` reconstructs just enough of the canonical LR(1) automaton to explain a conflict in a merged LR(1) node. It searches for a shortest canonical path whose merged “shadow” reaches the problematic merged state.

## Important APIs/data structures
The main API is `Run(X)` parameterized by `tokens` of interest and a merged `goal : Lr1.node`. Inside, canonical nodes store `state : Lr0.lr1state`, optional `(symbol * ancestor)` backpointers, and a `shadow : Lr1.node`. It raises `Oops` if no witness path can be found.

## Control flow
The functor first restricts attention to merged nodes that can reach the goal via `Lr1.reverse_dfs`. It then restricts all canonical states to the requested token set, performs a breadth-first exploration from every relevant start state, interns states by LR(0) core, and tracks both canonical equality and merged shadow identity. Exploration stops by raising `Goal(node, tok)` when it finds a canonical conflict that also survives merged conflict resolution in the goal shadow. The returned values are reconstructed from ancestor links.

## Dependencies
It depends on `Grammar`, `Lr0`, `Lr1`, `Misc.qiter`, `ProductionMap`, `SymbolMap`, and token/set operations.

## Integration points
This module is a diagnostic sidecar for conflict reporting, not a normal parser-generation pass. It relies on `Lr1` as the authoritative merged automaton and on `Lr0` for canonical transition semantics.

## Risks
The code assumes a canonical witness should exist for merged conflicts; when not, it raises `Oops` and expects callers to degrade gracefully. Because it ignores transitions removed by resolved shift/reduce conflicts, its correctness depends on close coordination with merged conflict-resolution semantics.

## Test/build signals
The exception comment explicitly documents known pathological failures and expected graceful reporting. Useful signals are whether `.conflicts` generation succeeds and whether reported paths are stable under construction-mode changes.
