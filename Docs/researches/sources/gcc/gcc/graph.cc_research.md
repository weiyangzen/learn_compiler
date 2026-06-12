# Research: sources/gcc/gcc/graph.cc

## Purpose
`graph.cc` emits GraphViz/DOT representations of GCC control-flow graphs. It formats basic blocks and edges, clusters loop bodies when loop information is available, and manages the lifecycle of `.dot` graph dump files.

## Important APIs/data structures
- `print_graph_cfg(FILE*, function*)` and `print_graph_cfg(const char*, function*)` are the main CFG dump entry points.
- `clean_graph_dump_file` and `finish_graph_dump_file` open/initialize/finalize a whole DOT file.
- Internal helpers include `open_graph_file`, `draw_cfg_node`, `draw_cfg_node_succ_edges`, `draw_cfg_nodes_no_loops`, `draw_cfg_nodes_for_loop`, `draw_cfg_nodes`, `draw_cfg_edges`, `start_graph_dump`, and `end_graph_dump`.
- `pretty_printer`, `basic_block`, `edge`, `loop`, and CFG iterators/macros (`FOR_EACH_BB_FN`, `FOR_ALL_BB_FN`, `FOR_EACH_EDGE`) are the main data structures.

## Control flow
- `open_graph_file` appends the `.dot` suffix and opens the target, fataling on failure.
- Node emission chooses shape/color by block kind and partition:
  entry/exit use diamonds,
  normal blocks use record nodes,
  hot/cold partitions get different fill colors.
- If loop-tree information is available for `cfun`, `draw_cfg_nodes` recursively clusters nested loops with labeled subgraphs; otherwise it falls back to reverse-postorder plus unreachable-block dumping.
- `draw_cfg_edges` temporarily snapshots existing `EDGE_DFS_BACK` flags, recomputes them with `mark_dfs_back_edges`, emits styled/color-coded edges, then restores original flags and adds an invisible ENTRY->EXIT edge to improve layout.
- `print_graph_cfg` emits a subgraph per function, ensuring nodes are printed before edges so GraphViz clusters render correctly.
- File-level helpers wrap a whole dump in `digraph "base" { ... }`.

## Dependencies
- Includes CFG, loop, dominance/analysis, pretty-print, diagnostics, and dumpfile headers.
- Depends on GCC CFG APIs such as `pre_and_rev_post_order_compute_fn`, `loops_for_fn`, `get_loop_body_in_bfs_order`, and `mark_dfs_back_edges`.
- Uses `dump_bb_for_graph` to format block contents according to current dump flags.

## Integration points
- Exposed declarations in `graph.h` make this functionality available to GCC dump infrastructure and passes wanting CFG visualizations.
- The overload that temporarily swaps `dump_flags` integrates graph emission with existing textual dump-detail controls.
- Loop and CFG analyses feed richer graph output when already available.

## Risks
- The file mutates `EDGE_DFS_BACK` flags transiently and restores them manually; bugs there could perturb later consumers if the contract changes.
- Graph output is presentation-focused, but it depends on live CFG and loop state; stale or partially built analysis information can degrade the dump or misrepresent structure.
- The comments note dependence on `fun == cfun` for some loop/dominance APIs, which is a subtle integration constraint.

## Test/build signals
- Successful production of readable `.dot` files for CFG dumps is the main signal.
- Presence of loop clusters, edge probability labels, and partition coloring are visible behavioral checks.
- Since failure to open the output is fatal, dump-path handling is part of build/test robustness for passes using graph dumps.
