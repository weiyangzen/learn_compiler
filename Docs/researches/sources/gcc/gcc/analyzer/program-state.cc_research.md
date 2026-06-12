# Research: sources/gcc/gcc/analyzer/program-state.cc

## Purpose
`program-state.cc` implements the analyzer's persistent abstract state: the `region_model` plus one sparse `sm_state_map` per checker state machine. It also owns state hashing/equality, liveness-based purging, leak detection, call-summary replay, and merge logic.

## Important APIs/data structures
- `extrinsic_state`: shared immutable context containing checker state machines, logger, engine, and access to the `region_model_manager`.
- `sm_state_map`: sparse mapping from `svalue*` to checker states plus origins, with a separate global state.
- `program_state`: owns the `region_model`, checker maps, and `m_valid`.
- `state_change_visitor` support is declared in the header and implemented through `for_each_state_change` elsewhere in the file set.
- Helper logic:
  - `canonicalize_svalue`,
  - liveness/unknown-change purging,
  - `detect_leaks`,
  - `replay_call_summary`,
  - `impl_call_analyzer_dump_state`.

## Control flow
- Construction initializes a fresh `region_model` and one `sm_state_map` per checker from `extrinsic_state`.
- `sm_state_map::get_state` is layered:
  1. canonicalize the svalue,
  2. check explicit mapping,
  3. try inherited state from parent regions/subvalues,
  4. try checker-specific alternate inheritance,
  5. fall back to the checker's default state.
- State updates are EC-aware: `set_state(region_model*, sval, ...)` consults the constraint manager's equivalence class and writes all equivalent svalues.
- Liveness purging (`on_liveness_change`) removes dead explicit checker state, reports unpurgeable leaks, and preserves effective state for state machines with alternate inheritance if purging would otherwise change meaning.
- `program_state::prune_for_point` uses the exploded graph's purge map to drop dead SSA/decl bindings while avoiding loss of leak-relevant state; after purging it runs `detect_leaks` and canonicalizes the model.
- `detect_leaks` computes reachable svalues from source and destination states, identifies source-only dead svalues, reports leaks through the region-model context, then purges dead checker state, dead constraints, and dead heap dynamic extents.
- Merging proceeds checker-first via `sm_state_map::can_merge_with_p` and then region-model merge; success requires both sides to agree on a merged representation.
- `replay_call_summary` replays both the region model and all checker maps from a summarized callee back into caller state.

## Dependencies
- Core analyzer components: `region-model.h`, `store.h`, `constraint-manager.h`, `supergraph.h`, `exploded-graph.h`, `state-purge.h`, `call-summary.h`.
- Diagnostics/debugging: `pending-diagnostic.h`, `diagnostic-manager.h`, state-graph and Graphviz helpers, text-art dump widgets.
- GCC support: CFG/GIMPLE/cgraph infrastructure, selftest framework.

## Integration points
- This file is the shared state substrate for operation execution in `ops.cc`.
- Checker state machines interact primarily through `sm_state_map` APIs and `extrinsic_state`.
- Leak detection is invoked from operation execution whenever an edge is produced.
- Summary replay ties per-function summary generation/consumption to ordinary abstract-state execution.
- Debug dump paths support analyzer-specific builtins like `__analyzer_dump_state` and graphical inspection.

## Risks
- State canonicalization, inherited-state logic, and EC-aware updates are tightly coupled; regressions can silently break deduplication or checker precision.
- Purging is intentionally nuanced to avoid false leak reports and lost taint-like state; this is a high-risk area for precision/performance tradeoffs.
- Hash/equality assume region-model and per-checker maps stay fully consistent after merges and canonicalization.
- `program_state` owns raw pointers (`m_region_model`) and cloned `sm_state_map` objects, so lifecycle correctness matters.

## Test/build signals
- Built under `ENABLE_ANALYZER`.
- Contains substantial selftests for `sm_state_map`, basic program-state construction, string-literal handling, and merge behavior.
- Extensive logging and dump support provide strong runtime introspection for debugging abstract-state issues.
