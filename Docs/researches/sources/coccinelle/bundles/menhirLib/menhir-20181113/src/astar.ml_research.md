# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/astar.ml

## Purpose
This module implements A* search over an implicit graph with integer edge costs, reusable for both heuristic search and plain Dijkstra when the estimate is zero.

## Important APIs/Data Structures
- `Make` consumes a graph signature with `sources`, `successors`, and admissible `estimate`.
- Public path representation is `type path = Edge of label * path | Source of node`.
- Internal `inode` records store the graph node, best known cost, heuristic estimate, reconstructed path, doubly linked-list pointers, and queue priority.
- Module `M` hashes graph nodes to `inode` records; module `P` is a bucketed priority queue built on `MenhirLib.InfiniteArray`.

## Control Flow
Initialization inserts every source node into both the hash table and the queue with priority `estimate node`. `search` repeatedly extracts the lowest-priority open node, reports it through the callback, then relaxes every outgoing edge. A previously seen successor is updated only if the new path is cheaper, in which case its queue priority decreases. Unseen successors get new `inode` records and enter the queue. When the queue is empty, `search` returns closures for final distance and path lookup.

## Dependencies
It depends on the caller’s hash/equality implementation, `Hashtbl.Make`, and `MenhirLib.InfiniteArray`.

## Integration Points
The implementation is generic and independent of Menhir grammar types, but it clearly exists as an internal search utility for automaton analyses elsewhere in the codebase.

## Risks
The bucketed queue assumes nonnegative priorities and reasonable path lengths; otherwise the sparse infinite array can grow very large. Overflow on `new_cost + estimate` is guarded only by assertions. The search visits all reachable nodes when no goal-directed pruning is effective.

## Test/Build Signals
Tests should cover zero-heuristic equivalence to Dijkstra, decreased-priority updates, multiple sources, unreachable nodes returning `max_int`/`Not_found`, and correctness of `reverse` path reconstruction.
