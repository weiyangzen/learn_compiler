# Research: sources/gcc/gcc/analyzer/impl-sm-context.h

## Purpose
Provides the concrete analyzer implementation of `sm_context`, connecting state-machine checkers to exploded-graph state, diagnostics, path termination, and region-model queries.

## Important APIs/Data Structures
- Constructor captures graph, state-machine index, old/new program state, old/new state maps, diagnostic node, path context, and unknown-side-effects flag.
- State accessors: `get_state(tree)`, `get_state(const svalue *)`, `get_global_state`.
- Mutators: `set_next_state`, `set_global_state`, `clear_all_per_svalue_state`, `on_custom_transition`.
- Diagnostic hooks: `warn(tree, ...)`, `warn(const svalue *, ...)`, `get_diagnostic_tree`.
- Semantic helpers: `get_fndecl_for_call`, `is_zero_assignment`, `unknown_side_effects_p`, `get_emission_location`, old/new program-state accessors.

## Control Flow
- Checkers query old-state information from `m_old_state`/`m_old_smap`.
- Transitions write into `m_new_state`/`m_new_smap`, typically using new svalues to avoid uninitialized-value mismatches.
- Warnings are funneled to `diagnostic_manager`; if a diagnostic terminates the path and followups are suppressed, `path_context::terminate_path` is invoked.
- Custom transitions call back into `custom_transition::impl_transition` with the active graph and diagnostic node.

## Dependencies
- Depends on `sm_context`, `exploded_graph`, `program_state`, `sm_state_map`, `path_context`, `pending_diagnostic`, and region-model helpers such as `impl_region_model_context`.
- Uses GCC globals like `flag_analyzer_suppress_followups`.

## Integration Points
- Core adapter used by every state-machine checker during transfer functions.
- Connects checker diagnostics to the exploded graph's diagnostic manager.
- Exposes user-friendly tree selection for diagnostics by consulting the region model.

## Risks
- Correctness depends on consistently distinguishing old vs new state; mixing them would create spurious transitions or warnings.
- Several methods intentionally use `nullptr` contexts to suppress secondary warnings, which is subtle and easy to misuse if extended.
- Path termination behavior depends on global flags and optional `path_context`.

## Test/Build Signals
- Header-only implementation implies behavior is exercised indirectly by all analyzer state-machine tests.
- Logging calls throughout provide traceability in analyzer debug runs.
