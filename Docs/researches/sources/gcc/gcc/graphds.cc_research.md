# Research: sources/gcc/gcc/graphds.cc

## Purpose
`graphds.cc` implements a small generic directed-graph utility layer for GCC. It provides graph construction, edge iteration, vertex identification, DFS traversal, strongly connected component computation, dominator-tree support routines, dumping, and memory management.

## Important APIs/data structures
- Public graph constructors/utilities:
  `new_graph`, `add_edge`, `identify_vertices`, `dump_graph`, `for_each_edge`, and `free_graph`.
- Analysis entry points:
  `graphds_dfs`, `graphds_scc`, and `graphds_domtree`.
- Internal DFS helpers:
  `dfs_edge_src`, `dfs_edge_dest`, `foll_in_subgraph`, `dfs_fst_edge`, and `dfs_next_edge`.
- Dominator support helper:
  `tree_nca` computes nearest common ancestors over parent-link trees.
- Core data structures come from `graphds.h`:
  `graph`, `vertex`, `graph_edge`, and callback typedefs.

## Control flow
- `new_graph` allocates a graph and all vertices from an obstack-backed arena.
- `add_edge` allocates a new edge, links it into predecessor and successor adjacency lists, and returns it for optional caller-owned metadata.
- `identify_vertices` merges all incoming/outgoing edges of one vertex into another by retargeting edge endpoints and splicing adjacency lists.
- `graphds_dfs` performs an iterative DFS from a caller-provided start queue, optionally in reverse and/or on a bitmap-defined subgraph and with edge-filter callbacks. It writes postorder to an optional vector and numbers connected components by restart count.
- `graphds_scc` uses Kosaraju:
  first reverse-DFS to compute postorder,
  then forward DFS in reverse-postorder to assign SCC ids and optionally produce SCC-grouped output ordering.
- `for_each_edge` iterates all successor lists and invokes a callback.
- `free_graph` releases the obstack arena and the graph object itself.
- The later part of the file computes dominator-tree information by repeatedly using parent/NCA logic over graph relationships.

## Dependencies
- Includes GCC infrastructure headers `bitmap.h` and `graphds.h`.
- Uses GCC allocation helpers and bitmap iteration macros.
- Depends on `vec<int>` for traversal output and on caller-provided callbacks for edge filtering and per-edge processing.

## Integration points
- This file is a reusable utility layer for GCC analyses that need generic graph traversal independent of CFG-specific data structures.
- `graphite` and other dependence/analysis code can use these routines for SCC/DFS/dominator-like computations over custom graphs.
- `dump_graph` provides a quick DOT-like textual visualization for debugging these generic graphs.

## Risks
- `identify_vertices` rewires edges in place without deduplication; callers must understand that self-loops or parallel edges may result.
- DFS and SCC logic rely on component/post fields stored directly in vertices, so concurrent or nested analyses on the same graph object must coordinate carefully.
- The subgraph and skip-edge callback mechanisms add flexibility but make traversal semantics more subtle, especially for dominator/SCC correctness.

## Test/build signals
- Correct SCC counts/orderings and DFS postorder output are the main behavioral signals.
- Obstack-backed allocation plus explicit `free_graph` means memory-lifetime issues show up through long-running compiler analysis workloads rather than isolated unit tests.
- `dump_graph` output is a useful debugging signal when validating graph structure before or after transformations.
