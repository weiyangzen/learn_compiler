# Research: sources/gcc/gcc/graphds.h

## Purpose
`graphds.h` defines the generic graph data structures and public APIs used by GCC’s graph utility layer. It describes the in-memory representation for vertices and edges plus the traversal/analysis function signatures implemented in `graphds.cc`.

## Important APIs/data structures
- `struct graph_edge` stores `src`, `dest`, predecessor/successor linked-list pointers, and an opaque `data` pointer.
- `struct vertex` stores predecessor/successor adjacency heads, DFS/SCC metadata (`component`, `post`), and an opaque `data` pointer.
- `struct graph` stores vertex count, vertex array, and an obstack allocator.
- Public functions:
  `new_graph`, `dump_graph`, `add_edge`, `identify_vertices`, `graphds_dfs`, `graphds_scc`, `graphds_domtree`, `for_each_edge`, and `free_graph`.
- Callback typedefs:
  `skip_edge_callback` filters traversal edges,
  `graphds_edge_callback` visits edges during iteration.

## Control flow
- Callers allocate a graph with `new_graph`, populate it via `add_edge`, run traversals/analyses through `graphds_dfs`/`graphds_scc`/`graphds_domtree`, optionally inspect or annotate `data` pointers, and eventually release memory with `free_graph`.
- Traversal APIs are stateful over the `vertex` metadata fields, so callers typically treat a graph as analysis-owned for the duration of a pass.

## Dependencies
- Requires GCC support types such as `obstack`, `vec<int>`, and `bitmap`.
- The API is coupled directly to the implementation in `graphds.cc`.

## Integration points
- Provides a compiler-internal generic graph substrate for analyses that do not want to depend on CFG-specific node/edge structures.
- The `void *data` hooks let higher-level passes attach domain-specific payloads to vertices and edges without changing this layer.

## Risks
- The representation is deliberately low-level and mutable; callers can easily violate invariants if they manipulate adjacency lists directly instead of through helpers.
- Reuse of `component` and `post` fields across algorithms means consumers must understand that one analysis overwrites another’s metadata.

## Test/build signals
- Header/implementation synchronization is the main build signal.
- Successful consumers of DFS/SCC/domtree routines validate the API indirectly; there is no standalone guardrail in this header itself.
