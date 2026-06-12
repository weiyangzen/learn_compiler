# Research: sources/gcc/gcc/analyzer/trimmed-graph.cc

## Purpose
Implements the trimmed exploded-graph view declared in `trimmed-graph.h`. The core job is to compute the backward-reachable slice of an `exploded_graph` ending at a selected destination node, then materialize a deterministic wrapper graph for visualization or inspection.

## Important APIs/data structures
- `trimmed_node::dump_dot`
- `trimmed_edge::trimmed_edge`
- `trimmed_edge::dump_dot`
- `trimmed_graph::trimmed_graph`
- `trimmed_graph::log_stats`
- Uses `auto_vec<const exploded_node *> worklist`
- Stores selected originals in `m_enodes` and `m_eedges`
- Builds `m_map_from_enode_to_tnode` for edge construction

## Control flow
The constructor is the main algorithm:
1. Seed a worklist with `inner_dst_node`.
2. Walk backward over predecessor edges (`m_preds`), adding unseen source nodes to `m_enodes` and all traversed predecessor edges to `m_eedges`.
3. Iterate original `inner_graph.m_nodes` in vector order, creating `trimmed_node` objects only for nodes selected into `m_enodes`.
4. Iterate original `inner_graph.m_edges` in vector order, creating `trimmed_edge` objects only for edges selected into `m_eedges`, using the node map to find trimmed endpoints.

`dump_dot` for nodes and edges simply delegates to the preserved inner objects using wrapped dump arguments. `log_stats` prints counts of materialized nodes and edges.

## Dependencies
- Includes broad analyzer graph/state headers: logging, state machines, pending diagnostics, diagnostic manager, call strings, program point, store, region model, constraint manager, supergraph, program state, exploded graph, trimmed graph
- Despite the wide include set, the implementation uses only a narrow graph-oriented subset directly
- Gated by `#if ENABLE_ANALYZER`

## Integration points
- Consumes `exploded_graph` storage directly, including `m_nodes`, `m_edges`, and predecessor vectors
- Produces a `digraph<tg_traits>` that generic graph dumping can render
- Deterministic iteration over original vectors is an explicit integration choice to keep output stable

## Risks
- The graph is a shallow wrapper; if the original graph mutates or is destroyed, stored inner pointers become invalid
- Backward reachability only follows predecessor edges, so correctness depends on `m_preds` being complete
- Determinism is preserved for emitted nodes/edges, but the initial hash-set population still assumes no logic depends on hash iteration order
- The file includes much more analyzer infrastructure than it uses, increasing rebuild surface

## Test/build signals
- Straightforward implementation with clear comments around determinism
- No local assertions, so malformed input graphs would likely fail later through map lookups or generic graph code
- Likely validated by analyzer graph dump tests, especially around pruned path visualization
