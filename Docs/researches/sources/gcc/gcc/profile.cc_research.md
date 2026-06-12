# Research: sources/gcc/gcc/profile.cc

## Purpose

`profile.cc` is GCC's main CFG profiling pass implementation. It has two major responsibilities:

- Instrument CFG edges, conditions, paths, and value histograms so runtime coverage/profile data can be collected.
- Read previously collected execution counts, reconstruct full CFG edge and basic-block counts, repair inconsistencies when requested, and annotate CFG edges with `profile_probability`.

This file is the operational core of edge-based profiling and branch-probability reconstruction.

## Important APIs And Data Structures

- Global profile storage:
  - `vec<gcov_type> bb_gcov_counts`
  - `hash_map<edge,gcov_type> *edge_gcov_counts`
  - `gcov_summary *profile_info, *gcov_profile_info`
- Edge/block aux data:
  - `struct edge_profile_info` from `profile.h`, accessed through `EDGE_INFO(e)`
  - local `struct bb_profile_info`, accessed through `BB_INFO(b)`
- Performance/accounting totals:
  - `total_num_blocks`, `total_num_edges`, `total_num_edges_ignored`, `total_num_edges_instrumented`, `total_num_blocks_created`, `total_num_passes`, `total_num_times_called`, `total_hist_br_prob`, `total_num_branches`, `total_num_conds`
- AutoFDO/FDO comparison data:
  - `struct afdo_fdo_record` and nested `bb_record`
- Primary entry points:
  - `branch_prob(bool thunk)`
  - `read_thunk_profile`
  - `init_branch_prob`
  - `end_branch_prob`
  - `coverage_instrumentation_p`
- Key internal helpers:
  - Instrumentation: `instrument_edges`, `instrument_values`
  - Count loading/reconstruction: `get_exec_counts`, `read_profile_edge_counts`, `set_bb_counts`, `compute_branch_probabilities`
  - Consistency handling: `is_edge_inconsistent`, `correct_negative_edge_counts`, `is_inconsistent`
  - CFG shaping: `find_spanning_tree`, `find_group`, `union_groups`

## Control Flow

- `branch_prob` is the main orchestration path.
  - It first normalizes the CFG by adding call edges and fake exits, then handles abnormal-edge cases by inserting fake entry/exit edges and occasionally splitting blocks.
  - It builds an edge list, allocates `edge_profile_info` aux storage, compacts basic blocks, and marks ignored edges such as abnormal edges or musttail-following edges.
  - It computes a spanning tree with `find_spanning_tree`; non-tree non-ignored non-fake edges become instrumentation candidates.
  - It emits `.gcno` structural metadata when coverage output is enabled, including blocks, arcs, and line mappings.
  - It optionally gathers value-profiling candidates with `gimple_find_values_to_profile`.
  - If reading profile feedback, it calls `compute_branch_probabilities`, and if value profiling is enabled it also calls `compute_value_histograms`.
  - It removes fake edges, initializes gcov profiler support when needed, instruments condition coverage, instruments edge counters, instruments prime paths, commits inserted GIMPLE, and closes coverage output.
  - When profile feedback was read successfully, it also updates loop iteration estimates and function frequency.
- `compute_branch_probabilities` is the main reconstruction algorithm.
  - It allocates block/edge count storage and initializes per-block unknown predecessor/successor counters.
  - It loads instrumented edge counts with `read_profile_edge_counts`.
  - It iteratively solves the flow graph by conservation: when all preds or succs are known, infer block count; when block count plus all but one incident edge are known, infer the missing edge count.
  - It verifies consistency with `is_inconsistent`.
  - If allowed, it repairs inconsistencies by zeroing negative edges, recomputing block counts, and calling `mcf_smooth_cfg`; otherwise it emits errors.
  - It converts final edge counts to `profile_probability`, handles special cases such as call/exit anomalies, guessed-zero partial training, and fallback equal distribution when profile data is absent.
- `find_spanning_tree` uses a union-find structure over `basic_block::aux`.
  - It first prefers abnormal/fake/exit edges to avoid instrumenting hard or impossible edges.
  - It then adds remaining edges in sorted frequency order to minimize instrumentation cost.
- `end_branch_prob` reports aggregate instrumentation/profiling statistics and dumps AFDO/FDO comparison tables when enabled.

## Dependencies

- CFG/GIMPLE infrastructure: `cfghooks.h`, `cfganal.h`, `gimple.h`, `gimple-iterator.h`, `tree-cfg.h`, `cfgloop.h`.
- Coverage runtime and file formats: `coverage.h`, gcov tags, and runtime profiler initialization helpers.
- Callgraph and profile consumers: `cgraph.h`, `auto-profile.h`, `value-prof.h`.
- Numeric profile model: `profile.h`, `profile-count.h` transitively, `sreal.h`.
- Diagnostics and dump output: `dumpfile.h`, `diagnostic-core.h`, `file-prefix-map.h`.
- Backend/RTL presence is included because profiling touches whole-function CFG state, not just pure GIMPLE constructs.

## Integration Points

- Writes `.gcno` metadata during compilation and expects `.gcda` execution counts at feedback-read time.
- Uses `mcf_smooth_cfg` from elsewhere to repair flow inconsistencies.
- Calls numerous coverage/profiler helpers such as `gimple_gen_edge_profiler`, `coverage_counter_alloc`, `coverage_begin_function`, `coverage_end_function`, `gimple_init_gcov_profiler`, and path/condition instrumentation hooks.
- Feeds loop-analysis and function-frequency subsystems after counts are reconstructed.
- Exposes `coverage_instrumentation_p` as a small public predicate for other code to query whether CFG coverage/profiling is active.

## Risks

- The pass mutates CFG shape by adding fake edges and splitting blocks; subtle mistakes here can break later passes or mismatch gcov metadata with runtime behavior.
- Count reconstruction relies on flow-conservation assumptions and iterative solving. Unexpected CFG forms or missing instrumentation can yield inconsistent profiles.
- The abnormal-edge and musttail handling is full of special cases. Those paths are hard to validate exhaustively and are sensitive to CFG semantics.
- Repairing inconsistent profiles with `mcf_smooth_cfg` is a recovery path, not equivalent to correct original data; later optimizations may still act on approximated counts.
- The file integrates instrumentation, metadata emission, feedback reading, and statistic reporting in one place, which raises maintenance complexity.

## Test/Build Signals

- The code emits many dump-file diagnostics and statistics, indicating dump-driven validation is a core maintenance tool.
- There are numerous `gcc_assert` and `gcc_checking_assert` calls in solver and CFG-transformation paths.
- The presence of `.gcno` writing, `.gcda` reading, and profiler counter allocation is a strong build/integration signal that this file sits on a compatibility boundary with GCC's gcov runtime and tooling.
- No dedicated file-local test harness is visible here; confidence depends on end-to-end profiling tests, checking builds, and dump inspection.
