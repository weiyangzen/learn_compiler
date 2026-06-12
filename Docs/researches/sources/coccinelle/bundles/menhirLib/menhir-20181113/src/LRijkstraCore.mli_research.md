# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/LRijkstraCore.mli

## Purpose
Specifies the public oracle produced by the core reachability analysis.

## Important APIs/data structures
Exports `Run(X)`, nested word module `W`, `query`, and summary counters `facts`, `edge_facts`, and `total_trie_size`.

## Control flow
The contract describes `query s nt a f` as enumeration rather than lookup, signaling that callers should expect multiple minimal witnesses for a given state/nonterminal/lookahead shape.

## Dependencies
Depends on `Grammar` types, especially `Lr1.node`, `Nonterminal.t`, and `Terminal.t`.

## Integration points
This is the direct interface consumed by `LRijkstra.ml`.

## Risks
Because `query` is callback-based and deliberately exposes little about internal memoization, callers must avoid assumptions about ordering or multiplicity beyond the documented meaning.

## Test/build signals
Build success and coherent `LRijkstra` search results are the effective signals for this interface.
