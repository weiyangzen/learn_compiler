# Research: sources/cargo/src/cargo/util/graph.rs

## Purpose
This module implements a small ordered directed graph abstraction used for dependency-like relationships where deterministic iteration order matters.

## Important APIs/Data Structures
- `Graph<N, E>` stores adjacency data as `im_rc::OrdMap<N, im_rc::OrdMap<N, E>>`.
- Core mutators are `new`, `add`, and `link`.
- Query helpers include `contains`, `edge`, `edges`, `iter`, `len`, and `is_path_from_to`.
- Traversal helpers include `sort`, `reversed`, `path_to_bottom`, and `path_to_top`.

## Control Flow
- `sort` performs a DFS-style traversal and appends nodes after visiting children, yielding a topological-style order for acyclic graphs.
- `reversed` walks every edge and constructs a new graph with reversed direction.
- `path_to_bottom` and `path_to_top` both use the private BFS helper `path_to`, which tracks backlinks and returns one shortest path by edge count.
- Debug assertions inside `path_to` validate that returned edge references still correspond to actual graph edges.

## Dependencies
- Uses `im_rc::OrdMap` for persistent ordered maps and standard `BTree*` collections for traversal state.
- The graph requires `N: Eq + Ord + Clone` and `E: Default + Clone`, with stronger bounds for equality and debugging impls.

## Integration Points
- Re-exported from `util/mod.rs`.
- Suitable for unit graphs, dependency graphs, or any Cargo logic that wants deterministic iteration plus lightweight path queries.

## Risks
- `sort` does not detect cycles; cyclic graphs still produce an order, but not a true DAG topological sort.
- `path_to_top` scans all nodes to discover reverse edges, so it is more expensive than direct adjacency traversal.
- Edge references returned from path methods depend on graph immutability during use.

## Test/Build Signals
This file has direct tests for path construction, self-loops, and `reversed()`. Debug formatting and equality implementations also help make failures inspectable.
