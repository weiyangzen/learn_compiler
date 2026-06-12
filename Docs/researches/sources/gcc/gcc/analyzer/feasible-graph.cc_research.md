# Research: sources/gcc/gcc/analyzer/feasible-graph.cc

## Purpose
Implements a secondary graph used to explore and visualize only feasible paths through the exploded graph, while still recording where infeasible transitions were rejected.

## Important APIs/Data Structures
- `base_feasible_node::dump_dot_id`: stable `.dot` node naming.
- `feasible_node`: stores a `feasibility_state` plus path length; `dump_dot` prints the replayed model rather than the original enode state.
- `infeasible_node`: captures a rejected constraint and prints it in graph dumps.
- `base_feasible_edge::dump_dot`: delegates labeling to the underlying exploded edge.
- `feasible_graph::add_node`, `add_feasibility_problem`, `make_epath`, `dump_feasible_path`, `log_stats`.

## Control Flow
- Feasible exploration code creates `feasible_node` instances as it replays possible edges.
- When an edge fails constraint replay, `add_feasibility_problem` terminates that branch with an `infeasible_node` and `infeasible_edge`.
- `make_epath` and `dump_feasible_path` walk predecessor chains backward to the origin, reverse the collected sequence, then emit either an `exploded_path` or textual trace.

## Dependencies
- GCC CFG and analyzer machinery: `program-point`, `region-model`, `constraint-manager`, `exploded-graph`, `exploded-path`.
- Graph infrastructure from `digraph.h` and graphviz dumping helpers.

## Integration Points
- Used by infinite-loop checking and other debugging/diagnostic workflows that need explicit feasible-vs-infeasible branching.
- Bridges back to `exploded_path` with `make_epath`.
- Uses `exploded_edge::dump_dot_label` and node program-point dumps for visualization.

## Risks
- Assumes the feasible graph is a tree; predecessor-count assertions would fail if callers ever reuse feasible nodes.
- Path-length and predecessor invariants are critical for correct backtracking.
- Dump code favors diagnostics over resilience and does not guard `fopen`.

## Test/Build Signals
- Built under `ENABLE_ANALYZER`.
- Extensive dot/text dump support indicates use in debug-assisted regression workflows.
- `log_stats` exposes explicit counters for feasible/infeasible node/edge totals, useful for analyzer tracing.
