# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/invariant.ml

## Purpose
Computes structural invariants about the LR automaton stack: known stack symbols, possible predecessor states in each stack cell, which states must be physically represented, which symbols must track positions, and which states can peek at `error`.

## Important APIs/Data Structures
- Stack-shape queries: `stack`, `prodstack`, `gotostack`, abstract `word`, `fold`, `fold_top`, `print`.
- Error-rewind model: `instruction = Die | DownTo of word * state`, with `state = Represented | UnRepresented of Lr1.node`.
- Representation analysis: `represented`.
- Position-tracking analysis: `startp`, `endp`.
- Misc/error helpers: `universal`, `errorpeeker`.
- Internal fixed-point lattices: `StateVector`, `StateLattice`, and custom imperative map `M` for `(Symbol.t * where)` position constraints.

## Control Flow
The module first computes a predictable stack-symbol prefix for each LR(0)/LR(1) state by inspecting item dot positions. It then runs a least fixed-point computation over predecessor links to populate each stack cell with sets of possible states. Using these results, it derives production-time stacks and unifies representation decisions with union-find according to four conditions: shared stack cells, multi-target gotos, error-handling ambiguity, and `$syntaxerror` usage. A second constraint system computes which symbols must record start/end positions based on action keywords, propagated nonterminal position needs, epsilon reductions, and `$endpos($0)` handling. Finally, it overapproximates states that can peek at `error` by following reduce-on-error heads through goto targets.

## Dependencies
Relies on `Grammar`, `Conflict`, `Lr0`, `Lr1`, `Item`, `Fix`, `FixSolver`, `Maps`, `UnionFind`, `MenhirLib.General.take`, `Keyword`, `Action`, `Error`, and `Time`.

## Integration Points
The results feed the code back-end, Coq back-end, and `.messages` generation. It is not used by the table back-end, which is explicitly noted in the interface comments.

## Risks
This module is analysis-heavy and depends on numerous automaton invariants. It uses overapproximations in several places, especially `errorpeeker`, and many impossible cases are guarded by assertions. Representation decisions are global per state, not context-sensitive, which simplifies code generation but may miss finer optimizations.

## Test/Build Signals
The module logs counts of represented states and symbols tracking positions, then emits `Time.tick "Constructing the invariant"`. Downstream parser code generation and error reporting are strong integration tests for these invariants.
