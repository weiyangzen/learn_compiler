# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/astar.mli

## Purpose
This interface exposes a generic A* search functor over an implicitly represented graph.

## Important APIs/Data Structures
- `Make` requires `node`, `label`, `sources`, `successors`, and an admissible `estimate`.
- Public outputs are `type path`, `reverse`, and `search`.
- `search` returns a distance lookup and a path lookup after exploring nodes in increasing estimated cost order.

## Control Flow
Callers supply a callback to observe discovery order, then use the returned lookup functions to inspect shortest-path results.

## Dependencies
The signature depends only on standard hashing contracts for nodes.

## Integration Points
Any Menhir analysis needing shortest paths over an implicit graph can reuse this module without knowing its internals.

## Risks
Correctness depends on `estimate` being a lower bound on actual remaining cost; the interface documents this but cannot enforce it.

## Test/Build Signals
Interface-level tests should verify `reverse` output ordering, monotone discovery order under admissible heuristics, and sensible behavior when `estimate` is constant zero.
