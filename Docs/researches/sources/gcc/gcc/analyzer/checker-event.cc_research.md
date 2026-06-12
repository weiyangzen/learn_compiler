# Research: sources/gcc/gcc/analyzer/checker-event.cc

## Purpose
This file implements the analyzer’s concrete diagnostic-path events. It converts exploded-graph activity and state transitions into user-facing descriptions, meanings, SARIF properties, and optional state graphs.

## Important APIs/Data Structures
- `event_kind_to_string`
- `checker_event` core behavior:
  - constructor adjusts effective function/depth for inlining
  - `prepare_for_emission`
  - `maybe_add_sarif_properties`
  - `maybe_make_diagnostic_state_graph`
  - `dump`, `debug`
- Concrete event implementations for:
  - textual/debug events
  - statement execution
  - state transitions and state changes
  - region creation
  - function entry
  - CFG edges
  - calls and returns
  - reconstructed inlined calls
  - `setjmp`/`longjmp` rewind
  - throw/unwind
  - final warning location

## Control Flow
- Each event class implements `print_desc` and often `get_meaning`; some override `prepare_for_emission` to capture stable event IDs back into state-transition or rewind data.
- `checker_event` constructor reinterprets location/fndecl/depth when `flag_analyzer_undo_inlining` is active by reading `inlining_info`.
- `prepare_for_emission` stores the owning path, pending diagnostic, and final event ID, then eagerly invokes `print_desc` so diagnostic-specific side effects occur before final emission.
- `state_transition_event`, `call_event`, `return_event`, and `warning_event` all delegate wording to `pending_diagnostic` when available, falling back to generic phrasing otherwise.
- `maybe_make_diagnostic_state_graph` asks the current `program_state` to build a digraph and can attach extra serialized state data in debug mode.

## Dependencies
- GIMPLE pretty-printing, SARIF support, state-graph diagnostics, inlining metadata, and logical-location mapping.
- Analyzer types including `program_state`, `state_transition`, `checker_path`, `pending_diagnostic`, `superedge`, and `callsite_expr`.

## Integration Points
- Central to emitted analyzer diagnostics: `checker_path` stores these events and diagnostics read their descriptions and meanings.
- Pending diagnostics inject domain-specific wording here rather than in the generic path builder.
- SARIF output and diagram/state-graph attachments pass through these event objects.

## Risks
- This file is a precision hotspot: small wording or event-order changes directly affect user-visible diagnostics and regression baselines.
- Many behaviors depend on late binding to `pending_diagnostic`, so event descriptions are not immutable until emission time.
- Inlining correction and event-ID cross-references must stay synchronized with path construction or descriptions become misleading.

## Test/Build Signals
- Compiled only with `ENABLE_ANALYZER`.
- Event kind strings, meanings, and descriptions are highly observable in analyzer test outputs.
- SARIF properties and optional state-graph output provide additional structured validation signals.
