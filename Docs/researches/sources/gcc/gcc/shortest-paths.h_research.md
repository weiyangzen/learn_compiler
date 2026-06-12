# Research: sources/gcc/gcc/shortest-paths.h

## Purpose
This header implements a reusable template for shortest-path computation on GCC-internal directed graphs using Dijkstra-style traversal over unit-weight edges. It supports both "from one origin to all nodes" and "to one target from all nodes" queries.

## Important APIs/data structures
- `enum shortest_path_sense`: chooses forward (`SPS_FROM_GIVEN_ORIGIN`) or reverse (`SPS_TO_GIVEN_TARGET`) interpretation.
- `template <typename GraphTraits, typename Path_t> class shortest_paths`: owns computed distances and predecessor/successor edges.
- Constructor `shortest_paths(const graph_t &, const node_t *, shortest_path_sense)`: runs the algorithm immediately.
- `get_shortest_path(const node_t *)`: reconstructs a `Path_t` by chasing `m_best_edge`.
- `get_shortest_distance(const node_t *)`: returns the stored distance or `INT_MAX` for unreachable nodes.
- Internal state: `m_dist` and `m_best_edge`, indexed by node index.

## Control flow
- Constructor initializes all distances to `INT_MAX`, seeds the given node with distance `0`, and places every node index into a queue.
- Each iteration performs a linear scan to find the queued node with minimal current distance, removes it, and relaxes either successor edges or predecessor edges depending on `m_sense`.
- Relaxation uses a uniform edge cost of `1`.
- Path reconstruction follows `m_best_edge` until it reaches the given node; forward-sense paths are reversed before returning.

## Dependencies
- Requires graph types with `m_nodes`, per-node `m_index`, `m_succs`, `m_preds`, and per-edge `m_src`/`m_dest`.
- Uses GCC containers such as `auto_vec` and profiling support via `auto_timevar` with `TV_ANALYZER_SHORTEST_PATHS`.
- Assumes `Path_t` exposes `append_edge` and `reverse`.

## Integration points
- Generic enough for analyzer-style exploded graphs and other GCC graph models that satisfy the trait contract.
- Reverse-sense mode avoids building a separate reversed graph when callers want distances to a fixed target.
- Timevar instrumentation integrates pathfinding cost into GCC's performance accounting.

## Risks
- The queue minimum search is explicitly `O(N^2)` and has a FIXME to replace it with a priority queue; large graphs will pay for this.
- Edge weights are hardcoded to `1`, so the template is unsuitable for weighted graphs without modification.
- Correctness depends on stable node indices and trait conformance; malformed graph traits can corrupt indexing silently.

## Test/build signals
- No direct selftests here, but the `TV_ANALYZER_SHORTEST_PATHS` timer and generic design strongly suggest use in analyzer performance-sensitive code.
- Header-only implementation means compile errors surface in each instantiating translation unit.
