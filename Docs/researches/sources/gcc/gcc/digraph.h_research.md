# Research: sources/gcc/gcc/digraph.h

## Purpose
`digraph.h` provides GCC's generic directed-graph template family. It defines abstract node, edge, graph, and cluster types plus inline ownership and dot-dump helpers that concrete graph subsystems can reuse with strong typing.

## Important APIs/Data Structures
- `template <typename GraphTraits> class dnode` owns predecessor and successor edge vectors `m_preds` and `m_succs` and requires a virtual `dump_dot`.
- `template <typename GraphTraits> class dedge` stores `m_src` and `m_dest`, supports `set_dest`, and requires a virtual `dump_dot`.
- `template <typename GraphTraits> class digraph` owns `auto_delete_vec<node_t> m_nodes` and `auto_delete_vec<edge_t> m_edges`, and exports `dump_dot_to_pp`, `dump_dot_to_file`, `dump_dot`, `add_node`, `add_edge`, and `add_any_extra_stmts`.
- `template <typename GraphTraits> class cluster` is the abstraction for hierarchical dot subgraphs.
- The traits contract requires `node_t`, `edge_t`, `dump_args_t`, and `cluster_t`.

## Control Flow
- `add_node` takes ownership by appending a node to `m_nodes`.
- `add_edge` takes ownership by appending the edge to `m_edges` and wiring it into the source's successor list and destination's predecessor list.
- `dedge::set_dest` rewires an existing edge by removing it from the old destination's predecessor list and inserting it into the new destination's predecessor list.
- `dump_dot_to_pp` emits the outer `digraph` wrapper, optional clustering, all node dumps, all edge dumps, any graph-specific extra statements, and the closing brace.
- `dump_dot_to_file` and `dump_dot` adapt that core printer dump to `FILE *` and path-based output.

## Dependencies
- Depends on GCC's pretty-printer facilities via `diagnostic.h` and `tree-diagnostic.h`.
- Uses `graphviz.h` for structured dot output helpers.
- Uses GCC container types such as `auto_vec` and `auto_delete_vec`.

## Integration Points
- Intended as reusable infrastructure for any GCC subsystem that wants strongly typed graph nodes and edges plus Graphviz export.
- The cluster abstraction allows higher-level analyses to project domain-specific hierarchy into dot files without changing the base graph container.
- `add_any_extra_stmts` is a customization hook for graph-wide dot attributes or non-node/non-edge statements.

## Risks
- The template assumes ownership and raw-pointer identity; misuse can create dangling pointers if clients store nodes or edges elsewhere and delete them manually.
- `find_edge_idx` and `set_dest` rely on edge presence invariants and call `gcc_unreachable` on corruption.
- `dump_dot` does not check `fopen` failure before passing the resulting `FILE *` to `dump_dot_to_file`.
- The `tree-diagnostic` pretty-printer decoder is hard-wired in `dump_dot_to_file`, so non-tree-oriented callers inherit that formatting choice.

## Test/Build Signals
- This header is exercised by `digraph.cc` selftests, including edge dumping and shortest-path use through concrete test traits.
- Because many methods are inline templates, compile-time breakage is the main signal when traits or printer APIs drift.
