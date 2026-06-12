# Research: sources/gcc/gcc/analyzer/supergraph-simplify.cc

## Purpose
`supergraph-simplify.cc` performs structural cleanup on the analyzer supergraph after construction. It removes unreachable nodes and redirects through certain no-op nodes to shrink the graph without discarding semantically important control-flow structure.

## Important APIs/Data Structures
- Anonymous `simplifier` class: owns the pass state and deferred deletions.
- `supergraph_manipulation::worklist`: queues nodes needing reconsideration after mutations.
- Deferred removal sets:
  - `std::set<supernode *> m_nodes_to_remove`
  - `std::set<superedge *> m_edges_to_remove`
- Mutation helpers:
  - `set_edge_dest`
  - `remove_node`
  - `remove_edge`
- `stats`: counts iterations, nodes removed, edges removed, and destination rewrites.

## Control Flow
- `supergraph::simplify` logs pre-pass stats, runs the simplifier under `TV_ANALYZER_SUPERGRAPH_SIMPLIFY`, then logs post-pass stats.
- The `simplifier` constructor queues every node. Its destructor performs the actual destructive cleanup by calling `supergraph::delete_nodes`, compacting `m_edges`, deleting queued edges, and logging stats.
- `consider_node` applies two local rewrites:
  - remove nodes with zero predecessors unless they are function-entry nodes;
  - if a node has exactly one outgoing edge, hand off to `consider_single_out_edge`.
- `consider_single_out_edge` preserves nodes or edges marked `preserve_p`.
- For a single outgoing no-op edge, it redirects all incoming edges to the successor when the node contributes no useful location information (`UNKNOWN_LOCATION` or same location as successor). This shrinks location-neutral pass-through nodes.
- Redirects and removals requeue affected endpoints so subsequent simplification decisions see updated topology.

## Dependencies
- Includes `analyzer/common.h`, `cgraph.h`, `timevar.h`, `analyzer/supergraph.h`, `analyzer/analyzer-logging.h`, `analyzer/supergraph-manipulation.h`, and `analyzer/bar-chart.h`.
- Uses supergraph internals directly (`m_nodes`, `m_edges`, `m_preds`, `m_succs`, `m_loc`, `m_id`) plus edge/node preserve flags defined in `supergraph.cc`/`supergraph.h`.
- Uses `VEC_ORDERED_REMOVE_IF` for compacting GCC vectors.

## Integration Points
- Intended to run after supergraph construction and before later analyses that benefit from a smaller graph.
- Respects `supernode::preserve_p`, `supernode::m_state_merger_node`, and `superedge::preserve_p`, so it integrates with graph-building decisions that deliberately inserted merge points or important CFG edges.
- `supergraph::log_stats` is reused before and after the pass to quantify effect on node/edge counts and per-function supernode distribution.

## Risks
- The pass is intentionally local and conservative; it does not attempt broader reachability or dominance reasoning, so simplification opportunities remain.
- Redirecting through equal-location no-op nodes improves compactness but can remove intermediate control points that might have been useful for debugging.
- Actual deletion is deferred until destructor time while the supergraph contains logically dead objects; callers must not inspect `m_nodes`/`m_edges` mid-pass assuming they are already compacted.
- Any future pass that depends on exact predecessor multiplicity or node identity could be sensitive to these rewrites.

## Test/Build Signals
- Compiled only with `ENABLE_ANALYZER`.
- Timed by `TV_ANALYZER_SUPERGRAPH_SIMPLIFY`.
- No file-local selftests; validation comes from logging, preserved-edge assertions, and downstream analyzer behavior on the simplified graph.
