# Research: sources/gcc/gcc/analyzer/feasible-graph.h

## Purpose
Declares the feasible-path graph abstraction layered on top of the exploded graph for replaying constraint-consistent paths and surfacing rejected edges.

## Important APIs/Data Structures
- `fg_traits`: graph traits binding feasible nodes, edges, graph, and clusters.
- `base_feasible_node`, `feasible_node`, `infeasible_node`: represent feasible states and infeasible termini.
- `base_feasible_edge`, `feasible_edge`, `infeasible_edge`: wrap underlying exploded edges.
- `feasible_graph`: owns creation of feasible/infeasible nodes, path conversion via `make_epath`, textual dumping, and infeasible counts.
- `feasible_cluster`: cluster type for graph dumping.

## Control Flow
- Callers add feasible nodes while replaying state.
- On rejection, `add_feasibility_problem` records the blocked transition without continuing expansion.
- Consumers can reconstruct an `exploded_path` from any feasible node by walking the tree backward.

## Dependencies
- Includes `analyzer/exploded-graph.h`.
- Uses `feasibility_state`, `region_model`, `rejected_constraint`, graph templates, and pretty-printer/graphviz infrastructure from included transitive headers.

## Integration Points
- Supports infinite-loop/infinite-recursion validation and path debugging.
- Reuses exploded-edge labels and exploded-node program-point information for visualization.

## Risks
- Header documents that multiple feasible nodes may map to one exploded node; downstream consumers must not assume uniqueness by inner node.
- Tree assumption is implicit in backtracking APIs.

## Test/Build Signals
- Analyzer-specific support header with explicit dump/stat interfaces rather than standalone tests.
- Presence of infeasible-edge accounting indicates expected use in debugging failing path replays.
