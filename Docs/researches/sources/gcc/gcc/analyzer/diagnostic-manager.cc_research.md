# Research: sources/gcc/gcc/analyzer/diagnostic-manager.cc

## Purpose
`diagnostic-manager.cc` implements the analyzer's deferred diagnostic pipeline. It stores diagnostics while the exploded graph is still growing, finds a best path to each saved issue, deduplicates equivalent findings, constructs an emission path of user-facing events, prunes that path for readability, and finally emits GCC diagnostics and optional dump/SARIF metadata. The file also owns feasibility-driven path search (`epath_finder`) and several readability heuristics for leak locations and path condensation.

## Important APIs/data structures
- `pending_location` wraps the exploded node plus `event_loc_info`, with an optional `fixer_for_epath` hook that can rewrite the final warning location once the chosen path is known (`pending_location::{ctors,to_json}`, lines 58-87).
- `epath_finder` computes the "best" `exploded_path` for a target node. In feasibility mode it searches a `trimmed_graph`/`feasible_graph`; otherwise it falls back to shortest-path-first and accepts possible infeasibility (`epath_finder`, lines 93-240, 342-493).
- `feasible_worklist` prioritizes feasible-graph exploration by known path length plus estimated remaining shortest distance (`feasible_worklist`, lines 246-324).
- `saved_diagnostic` is the persistent unit being emitted later: state machine pointer, path location, pertinent tree/svalue/state, pending diagnostic payload, optional trailing edge, duplicate set, notes, and saved contextual events (declaration in the header; constructor and helpers are implemented later in this file).
- `dedupe_key` and `dedupe_winners` partition saved diagnostics by semantic identity plus final location, then keep the shortest-path representative and let stronger findings supersede weaker ones (`dedupe_*`, lines 1238-1522).
- `pending_diagnostic_metadata` bridges saved-diagnostic metadata into SARIF output (`pending_diagnostic_metadata`, lines 1529-1546).
- `epath_rewind_context` plus `make_raw_dst_region_model` support backward dataflow annotation across an emitted path by rebuilding raw region-model snapshots without normal purge/merge effects (`epath_rewind_context`, `make_raw_dst_region_model`, lines 1705-1873).
- Path-construction helpers such as `build_emission_path`, `add_events_for_eedge`, `prune_for_sm_diagnostic`, `prune_interproc_events`, `prune_system_headers`, `consolidate_conditions`, and `consolidate_unwind_events` turn an `exploded_path` into a readable `checker_path` (`annotate_exploded_path` onward, lines 1879-3201).

## Control flow
1. Diagnostics are queued via `diagnostic_manager::add_diagnostic`, which immediately rejects warnings disabled by option state, then records a `saved_diagnostic` on both the manager and the owning exploded node (`add_diagnostic`, lines 1124-1169).
2. `emit_saved_diagnostics` is called after graph construction. It builds one shared `epath_finder`, asks every saved diagnostic to compute its best path, deduplicates them, applies cross-kind supersession, sorts winners, and emits each winner (`emit_saved_diagnostics`, lines 1484-1522).
3. `emit_saved_diagnostic` performs the per-diagnostic pipeline:
   - precompute `path_builder`
   - annotate the path with rewind/dataflow state
   - build a verbose `checker_path`
   - prune for relevance/readability
   - append saved context events and the final warning event
   - fix up locations and call the underlying `pending_diagnostic::emit` (`emit_saved_diagnostic`, lines 1553-1643)
4. `annotate_exploded_path` first walks forward to reconstruct raw source/destination region models for each edge, then walks backward to rewind dataflow and attach `diagnostic_state` and `state_transition` objects to each path element (`annotate_exploded_path`, lines 1879-1988).
5. `build_emission_path` iterates the chosen `exploded_path`, emitting state changes, CFG events, custom-edge events, call/return/function-entry events, and region-creation events (`build_emission_path`, `add_event_on_final_node`, `add_events_for_eedge`, lines 1994-2399).
6. `prune_path` then reduces noise in several passes: state-machine-focused filtering, interprocedural elision, optional system-header trimming, CFG/unwind consolidation, and final intraprocedural cleanup (`prune_for_sm_diagnostic` onward, especially lines 2558-3201).

## Dependencies
- Directly depends on analyzer internals: `pending-diagnostic`, `sm`, `program-point`, `program-state`, `exploded-graph`, `exploded-path`, `trimmed-graph`, `feasible-graph`, `checker-path`, `reachability`, `region-model`, `constraint-manager`, and `supergraph` (includes at lines 21-48).
- Uses GCC diagnostic infrastructure such as `gcc_rich_location`, logical locations, `inform_n`, `warning_enabled_at`, and SARIF support (`diagnostics/sarif-sink.h`, `gcc-rich-location.h`).
- Uses graph/path utilities such as `shortest_exploded_paths`, `fibonacci_heap`, and `json` objects indirectly through the analyzer graph types.

## Integration points
- Consumes diagnostics produced elsewhere through `pending_diagnostic`, `pending_note`, and `checker_event`.
- Reads engine-owned state via `diagnostic_manager::get_engine()` and `eg.get_ext_state()`.
- Writes back into GCC's normal diagnostic stream through `pending_diagnostic::emit`, note emission, duplicate-count `inform_n`, and optional dump files.
- Leak-specific location fixing integrates with analyzer execution state by inspecting chosen exploded paths and SSA writes (`leak_ploc_fixer_for_epath`, lines 257-493).
- Path pruning assumes event kinds and mapping helpers supplied by `checker_path`, call/return ops, and region-model tree reconstruction.

## Risks
- Feasibility fallback deliberately accepts shortest paths even when infeasible if `-fno-analyzer-feasibility` is active, which can preserve false positives or reject longer feasible paths in the simplified mode (lines 208-239).
- `dedupe_key::hash` and `dedupe_hash_map_traits::remove` are marked `TODO` (lines 1247-1251, 1305-1308), so correctness relies on equality checks and container behavior rather than a fully described hash/remove contract.
- `pending_location::to_json` omits `m_event_loc_info` with a `TODO` comment (lines 78-86), so JSON dumps lose final-location detail.
- Several pruning/readability steps are heuristic and can hide context if verbosity is low or if the variable-of-interest mapping across calls/returns is imperfect.
- Rewind annotation aborts early if custom edges or operations cannot rewind dataflow (`annotate_exploded_path`, lines 1944-1974), which can reduce explanation quality without stopping emission.

## Test/build signals
- This file is guarded by `#if ENABLE_ANALYZER`, so it only builds when analyzer support is enabled (line 50).
- It contains multiple dump hooks that act as built-in observability signals for debugging and tests: feasibility `.dot`/`.txt` dumps, exploded-path dumps, JSON dumps, and logger traces.
- Runtime assertions are dense (`gcc_assert` on path existence, shortest-distance sanity, diagnostic ownership, logical-location availability), indicating that debug/checking builds are expected to catch invariant violations early.
- There are no standalone tests in the file itself; the strongest local signals are option-gated dumps, duplicate counters, and warning emission behavior.
