# Research: sources/gcc/gcc/analyzer/engine.cc

## Purpose
`engine.cc` is the analyzer execution core. It wires together the supergraph, engine state, checker registration, the exploded-graph worklist algorithm, state/region-model callback plumbing, entrypoint discovery, path expansion across calls and returns, diagnostic creation triggers, optional dumps, and the top-level `run_checkers` entrypoint. In practice this file is the control center for symbolic exploration.

## Important APIs/data structures
- `impl_region_model_context` is the concrete bridge from region-model operations back into analyzer execution. It can queue diagnostics, add notes/events, notify state machines of leaks/conditions/PHIs/range changes, purge state, bifurcate paths, terminate paths, and expose checker-specific state maps (`impl_region_model_context`, lines 74-251, 682-880).
- `leak_ploc_fixer_for_epath` implements leak-specific location repair by examining the chosen emitted path, handling discarded return values, SSA overwrites, and exit-block returns (`leak_ploc_fixer_for_epath`, lines 257-493).
- `exploded_graph` methods in this file implement the main search mechanics:
  - `add_function_entry`
  - `get_or_create_node`
  - `add_edge`
  - `build_initial_worklist`
  - `process_worklist`
  - `maybe_process_run_of_enodes`
  - `process_node`
- `point_and_state::validate` is the key invariant check between `program_point`, call string, and region-model stack depth (`validate`, lines 887-913).
- The file also defines tainted-callback bootstrap helpers (`tainted_args_*`) that synthesize analysis entrypoints from `__attribute__((tainted_args))` functions and initializer callbacks (`tainted_args_*`, lines 2340-2918).
- `impl_on_ana_init` is the plugin-facing registration adapter for extra state machines and known functions (`impl_on_ana_init`, lines 4664-4757 vicinity, concretely 4696 onward in the raw scan and visible in the execution pipeline at lines 4820-4824).
- `impl_run_checkers` and `run_checkers` are the outer execution APIs (`impl_run_checkers`, lines 4762-4890; `run_checkers`, lines 4924-4950).

## Control flow
1. `run_checkers` sets up optional logging, preserves/restores `input_location`, and invokes `impl_run_checkers` (`run_checkers`, lines 4924-4950).
2. `impl_run_checkers` constructs the major global analysis objects in order:
   - force function bodies for LTO
   - create `region_model_manager`
   - build/fixup/sort/simplify the `supergraph`
   - construct `engine`
   - optionally build `state_purge_map`
   - create built-in checkers and register known functions
   - publish analyzer-init events for plugins
   - create `extrinsic_state`, `analysis_plan`, and the `exploded_graph` (`impl_run_checkers`, lines 4774-4840)
3. It then seeds the graph with initial entrypoints via `build_initial_worklist`, processes the worklist, optionally detects infinite loops, emits saved diagnostics, dumps graph artifacts/stats, and frees purge/dominance structures (`impl_run_checkers`, lines 4842-4889).
4. `build_initial_worklist` scans all functions with GIMPLE bodies, chooses top-level entrypoints via `toplevel_function_p`, adds them as function-entry nodes, and separately scans global initializers for tainted callback entrypoints (`build_initial_worklist`, lines 2959-2998 plus callback helpers above it).
5. `process_worklist` is the main fixed-point loop. It repeatedly pops worklist nodes, optionally bulk-merges or pairwise-merges equivalent states at merge points, processes the node, and enforces a global enode-count complexity limit (`process_worklist`, lines 3001-3171).
6. `process_node` handles one node:
   - mark processed
   - ignore the synthetic origin
   - if at an exit block, either synthesize an interprocedural return plus leak detection or finalize top-level leaks/call summaries
   - otherwise traverse each successor superedge, skipping EH edges, and let the edge operation mutate successor state and add successor nodes/edges (`process_node`, lines 3393-3535)
7. Throughout graph growth, `impl_region_model_context` is the callback sink used by operations/state machines to signal diagnostics, leak transitions, liveness changes, unexpected tree codes, path bifurcations, and path termination.

## Dependencies
- Pulls in a large fraction of analyzer infrastructure: call strings, program points, stores, region models, constraint managers, state machines, pending diagnostics, diagnostic manager, supergraph, program state, exploded graph/path, analysis plan, checker path, state purge, bar charts, call info, known-function manager, call summary, and `impl-sm-context` (includes at lines 21-64).
- Uses core GCC subsystems: CFG/GIMPLE, cgraph, folding, plugin/channel APIs, target endianness constants, string pool, attributes, tree dataflow, pretty printers, dominance info, and zlib for JSON dump compression.
- Relies on global analyzer flags and params for feasibility, merges, state purge, dump generation, warning policy, recursion limits, and complexity limits.

## Integration points
- `impl_region_model_context::warn_at`, `add_note`, and `add_event` connect region-model execution directly to `diagnostic_manager` (lines 111-145).
- State machines integrate at many points: leak notifications, liveness changes, unknown-value changes, condition and PHI notifications, bounded-range updates, and frame-pop hooks (lines 149-172, 682-836).
- Plugin integration happens through `analyzer_events_channel`, which can register additional state machines and known functions before `extrinsic_state` is finalized (lines 4820-4824).
- Function attributes integrate into entrypoint discovery: `tainted_args` on functions or callback-bearing fields causes synthetic tainted entrypoints and custom path events (lines 2431-2435, 2874-2918).
- Diagnostic emission is deferred entirely to `diagnostic_manager`, but this file determines when diagnostics are created by executing program operations and leak detection.

## Risks
- Complexity control is heavily heuristic. Node pruning, merging, per-program-point caps, recursion caps, and a hard global enode limit can all terminate exploration early, trading completeness for tractability (`get_or_create_node`, lines 2481-2610; `process_worklist`, lines 3149-3168).
- Unexpected tree codes simply invalidate the evolving state (`on_unexpected_tree_code`, lines 844-860), which avoids crashes but can silently drop coverage.
- Bulk and pairwise state merging are correctness-sensitive; if `can_merge_with_p` is too aggressive, feasible distinctions may collapse and later require feasibility repair or may hide bugs.
- `process_node` explicitly skips EH edges (lines 3513-3516), so exception-heavy behavior is intentionally underexplored except where custom unwind handling is modeled elsewhere.
- Leak suppression for returns from `main` is a policy choice (`on_state_leak`, lines 730-739) that may hide issues by design.

## Test/build signals
- The entire file is gated by `#if ENABLE_ANALYZER` (line 68).
- It exposes extensive debug/test observability: `.dot` dumps of supergraphs and exploded graphs, `.json.gz` dumps, textual node dumps, bar-chart stats, node-count warnings, and targeted `__analyzer_dump_exploded_nodes` support later in the file.
- Numerous `gcc_assert` validations and explicit `validate` calls indicate checking builds are expected to stress graph/state invariants continuously.
- Warning emissions such as `OPT_Wanalyzer_too_complex` are direct build/test signals that the analyzer bailed out or hit per-point complexity ceilings.
