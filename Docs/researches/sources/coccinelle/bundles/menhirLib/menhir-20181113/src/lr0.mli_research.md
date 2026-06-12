# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/lr0.mli

## Purpose
`lr0.mli` defines the public surface of the LR(0) automaton and the encoded LR(1) helper state used by later automaton construction stages.

## Important APIs/data structures
It exposes LR(0) nodes, entry-state access, item and incoming-symbol lookup, abstract `lr1state`, concrete `concretelr1state = TerminalSet.t Item.Map.t`, closure/export helpers, transition/reduction accessors, and state-comparison/merge predicates such as `compatible`, `eos_compatible`, and `error_compatible`.

## Control flow
The interface describes a two-level workflow: callers obtain LR(0) nodes and start LR(1) states from them, inspect or advance those states with `transitions`/`transition`, compare them with equality or subsumption/compatibility predicates, and optionally print kernel or closure views for diagnostics.

## Dependencies
It depends directly on `Grammar` types, `Item`, token sets/maps, and symbol maps.

## Integration points
This signature is the contract consumed by `lr1.ml`, `lr1partial.ml`, diagnostics, and any backend or analysis code that needs LR(0) cores plus lookahead-aware state operations.

## Risks
The interface exposes many semantic predicates whose exact meaning matters deeply to automaton construction. A caller can misuse `equal`, `subsume`, or `compatible` if it forgets the “same core” precondition noted in comments.

## Test/build signals
The rich printing and explicit comments around compatibility criteria are debugging and verification hooks. Compile-time signature matching and runtime automaton diagnostics are the main signals here.
