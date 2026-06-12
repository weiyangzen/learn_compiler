# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/Trie.mli

## Purpose
This interface exposes trie summaries of LR(1) outgoing nonterminal expansions for later search algorithms.

## Important APIs/Data Structures
- `module Make` produces abstract `type trie`.
- Traversal/build API: `stars`, `size`, `total_size`.
- Structural API: `compare`, `source`, `current`, `accepts`, `step`.
- Encoding API: `encode`, `decode`.
- `verbose` prints performance/debugging information.

## Control Flow
Callers invoke `stars` once to construct tries and consume each nontrivial star through a callback. Afterwards, they can query sizes and traverse individual tries via `step` and `accepts`.

## Dependencies
It opens `Grammar` and refers to `Lr1.node`, `Production.index`, `Symbol.t`, and fully-built automaton modules such as `Default`.

## Integration Points
The interface explicitly targets `LRijkstra`, making this a post-automaton-analysis helper rather than a front-end structure.

## Risks
The `size` and `total_size` contracts are stateful: they are only valid after `stars` has run. `step` may raise `Not_found`, so consumers must treat tries as sparse.

## Test/Build Signals
Contract tests should verify callback coverage for nontrivial states only, deterministic identity comparison for the same trie object, and successful `encode`/`decode` round-trips after construction.
