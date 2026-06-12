# Research: sources/gcc/gcc/analyzer/trimmed-graph.h

## Purpose
Declares a lightweight graph adapter that trims an `exploded_graph` down to the subset of nodes and edges that can reach a chosen destination node. It preserves enough structure for graph dumping and statistics while avoiding the full original graph.

## Important APIs/data structures
- Forward declarations: `trimmed_node`, `trimmed_edge`, `trimmed_graph`, `trimmed_cluster`
- `struct tg_traits`
  - ties `trimmed_*` types into the generic digraph framework
  - nested `dump_args_t` wraps `eg_traits::dump_args_t`
- `class trimmed_node : public dnode<tg_traits>`
  - constructor takes `const exploded_node *inner_node`
  - overrides `dump_dot`
- `class trimmed_edge : public dedge<tg_traits>`
  - constructor takes source/dest trimmed nodes plus `const exploded_edge *inner_edge`
  - overrides `dump_dot`
- `class trimmed_graph : public digraph<tg_traits>`
  - constructor takes `const exploded_graph &` and `const exploded_node *inner_dst_node`
  - `bool contains_p (const exploded_edge *eedge) const`
  - `void log_stats (logger *logger) const`
  - backing sets/maps: `m_enodes`, `m_eedges`, `m_map_from_enode_to_tnode`
- `class trimmed_cluster : public cluster<tg_traits>`

## Control flow
This header only exposes the object model. The intended flow is:
1. Construct `trimmed_graph` with a full graph and a destination node.
2. Query inclusion with `contains_p` or dump/log the resulting graph.
3. Let generic digraph/graphviz code operate through `tg_traits`.

## Dependencies
- Relies on analyzer graph infrastructure not included here: `dnode`, `dedge`, `digraph`, `cluster`, `graphviz_out`, `logger`, `exploded_graph`, `exploded_node`, `exploded_edge`, `eg_traits`
- Uses GCC hash containers: `hash_set`, `hash_map`
- All names live in namespace `ana`

## Integration points
- Wraps `exploded_graph` rather than duplicating analyzer semantics
- Designed for Graphviz dumping by delegating `dump_dot` through preserved inner nodes and edges
- `contains_p` allows outside code to test whether a specific original edge survives trimming

## Risks
- `contains_p` uses `const_cast` to call `hash_set::contains`, implying a non-const container API and a mild const-correctness smell
- The header assumes the inner graph/node/edge lifetimes outlive the trimmed wrapper
- Trait coupling means any change to the generic digraph API or `eg_traits::dump_args_t` will ripple here

## Test/build signals
- Header guard `GCC_ANALYZER_TRIMMED_GRAPH_H`
- Small API surface, but tightly coupled to generic graph templates
- Likely exercised indirectly by graph-dump or diagnostic-path tests rather than standalone unit tests
