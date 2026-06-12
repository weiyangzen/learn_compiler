# Research: sources/gcc/gcc/mcf.cc

## Purpose
Implements GCC's minimum-cost maximal-flow smoothing pass for profile counts. It repairs inconsistent basic-block and edge execution counts so CFG flow conservation holds after profile estimation or sampling.

## Important APIs/data structures
- Core graph types: `fixup_edge_type`, `fixup_vertex_type`, `fixup_graph_type`.
- Search/support types: `queue_type`, `augmenting_path_type`.
- Main algorithm stages: `create_fixup_graph`, `find_max_flow`, `compute_residual_flow`, `cancel_negative_cycle`, `find_minimum_cost_flow`, `adjust_cfg_counts`, `mcf_smooth_cfg`.
- Cost/capacity macros: `CAP_INFINITY`, `COST`, `MAX_ITER`, and edge-type enum values like `VERTEX_SPLIT_EDGE`, `REDIRECT_EDGE`, and `BALANCE_EDGE`.

## Control flow
- `mcf_smooth_cfg` initializes an empty fixup graph, builds it from the CFG, runs min-cost flow, applies corrected counts, and frees the graph.
- `find_max_flow` uses Edmonds-Karp style BFS augmenting paths to establish a feasible maximal flow.
- `compute_residual_flow` builds residual capacity information and reverse residual edges.
- `find_minimum_cost_flow` repeatedly cancels negative-cost cycles until none remain or an iteration cap is hit.
- `adjust_cfg_counts` translates solved flow deltas back into `bb_gcov_count`, `edge_gcov_count`, and edge probabilities.

## Dependencies
- Includes `backend.h`, `profile.h`, and `dumpfile.h`.
- Operates directly on GCC CFG concepts such as `basic_block`, `edge`, `cfun`, `ENTRY_BLOCK_PTR_FOR_FN`, and `profile_probability`.

## Integration points
- Used during profile smoothing to make block/edge counts self-consistent before later optimization passes consume them.
- Debug output integrates with GCC dump infrastructure via `dump_file`.

## Risks
- The algorithm is subtle and stateful; graph-construction mistakes propagate into silently wrong profile corrections.
- There is an explicit iteration cap for negative-cycle cancellation, so convergence may stop early under pathological graphs.
- The code contains hand-rolled math approximations (`mcf_ln`, `mcf_sqrt`) and many custom graph encodings, which complicates reasoning and maintenance.

## Test/build signals
- Profile-related regression tests are the practical signal: corrected CFG counts must satisfy conservation and preserve sensible probabilities.
- Dump output provides an additional debugging signal when `dump_file` is enabled.
