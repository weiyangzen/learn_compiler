# Research: sources/gcc/gcc/analyzer/diagnostic-manager.h

## Purpose
`diagnostic-manager.h` declares the analyzer component responsible for deferring, deduplicating, path-selecting, and emitting diagnostics after exploded-graph construction. It exposes the types that let other analyzer subsystems save diagnostics against exploded nodes while leaving final path selection and warning rendering to a later phase.

## Important APIs/data structures
- `pending_location` packages where a pending diagnostic should attach. Its core fields are the source `exploded_node *m_enode`, the user-visible `event_loc_info m_event_loc_info`, and an optional `fixer_for_epath` strategy object that can rewrite the location after the best path is known (lines 34-70).
- `pending_location::fixer_for_epath` is an extension hook with one virtual method, `fixup_for_epath`, for path-sensitive location repair such as leak diagnostics (lines 37-45).
- `make_ploc_fixer_for_epath_for_leak_diagnostic` is the factory for the leak-specific fixer implementation defined in the `.cc` file (lines 72-74).
- `saved_diagnostic` is the retained diagnostic record. It stores the originating checker/state-machine context, the tracked tree/svalue/state, the pending-diagnostic payload, the chosen best path and feasibility problem, duplicate bookkeeping, notes, and extra saved events (lines 78-147).
- `diagnostic_manager` is the orchestration class. Key public APIs are `add_diagnostic`, `add_note`, `add_event`, `emit_saved_diagnostics`, `emit_saved_diagnostic`, and JSON/state accessors (lines 160-250).
- Private helper methods show the internal stages explicitly: path annotation, emission-path construction, per-edge event creation, significance testing, and a multi-pass pruning/consolidation pipeline (lines 200-244).

## Control flow
The header describes a two-phase lifecycle:
1. During analysis, callers save diagnostics through one of the `add_diagnostic` overloads and may attach immediate notes/events to the most recent saved item (`add_note`, `add_event`) (lines 169-180).
2. After the exploded graph is complete, `emit_saved_diagnostics` selects and emits final diagnostics, delegating to path building, final-node event generation, per-edge event generation, and several pruning passes before issuing the warning (`emit_saved_diagnostics`, `emit_saved_diagnostic`, and helper declarations at lines 182-244).

The helper list also shows that pruning is layered rather than monolithic:
- state-machine-specific pruning
- unsuitable-expression cleanup
- interprocedural and system-header pruning
- CFG and unwind consolidation
- final cleanup for intraprocedural paths

## Dependencies
- Includes `analyzer/supergraph.h` and `analyzer/event-loc-info.h` directly (lines 24-25).
- The declarations depend on many analyzer types by transitive inclusion or forward use: `exploded_node`, `exploded_edge`, `exploded_graph`, `exploded_path`, `state_machine`, `svalue`, `pending_diagnostic`, `pending_note`, `checker_event`, `checker_path`, `feasibility_problem`, `path_builder`, and `engine`.
- Uses GCC support types such as `tree`, `location_t`, `pretty_printer`, `json::object`, `auto_vec`, and `auto_delete_vec`.

## Integration points
- Analyzer checkers and state machines integrate through `add_diagnostic`, supplying checker identity, tracked state, and a `pending_diagnostic` implementation.
- `saved_diagnostic` exposes SARIF-property injection, note emission, and saved-event replay hooks, so external diagnostic frontends and path renderers can consume richer metadata.
- `diagnostic_manager` keeps a back-pointer to `engine` (`m_eng`) and relies on exploded-graph data structures for feasibility/path reconstruction.
- The presence of overloads for both state-machine-specific and generic diagnostics indicates that not every warning is tied to a checker state machine.

## Risks
- The class interface exposes a lot of internal state transitions through many helpers, which makes correctness depend on preserving ordering between annotation, event creation, and pruning.
- `saved_diagnostic` stores raw pointers to analyzer state (`state_machine`, `svalue`, `exploded_edge`), so lifetime assumptions must hold until emission finishes.
- `add_note` and `add_event` implicitly target the most recently saved diagnostic; misordered caller usage could associate auxiliary context with the wrong warning.
- The header shows that `saved_diagnostic`'s stateful internals are intentionally non-copyable (`DISABLE_COPY_AND_ASSIGN`, line 133), a signal that accidental copying would be unsafe.

## Test/build signals
- This header has a narrow include surface and no inline heavy logic beyond trivial accessors, so most behavior is validated in the implementation file rather than here.
- The explicit helper decomposition and accessor surface are good seams for unit-style testing in surrounding GCC analyzer tests, even though no tests are embedded here.
- Build-wise, the header is guarded normally and is meant to compile as part of analyzer-enabled GCC builds; there are no standalone compile probes or conditional APIs inside this header.
