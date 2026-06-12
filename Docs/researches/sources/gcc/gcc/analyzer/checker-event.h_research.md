# Research: sources/gcc/gcc/analyzer/checker-event.h

## Purpose
This header declares the full class hierarchy of analyzer diagnostic events that populate `checker_path` objects.

## Important APIs/Data Structures
- `enum class event_kind` covering debug, CFG, calls, returns, setjmp/rewind, throw/unwind, warning, and more.
- Base class `checker_event : diagnostics::paths::event`.
- Large subclass family including:
  - `debug_event`, `custom_event`, `precanned_custom_event`
  - `statement_event`
  - `state_transition_event`
  - `region_creation_event` variants
  - `function_entry_event`
  - `state_change_event`
  - `superedge_event`, `cfg_edge_event`, `call_event`
  - `return_event`
  - consolidated CFG edge events
  - `inlined_call_event`
  - `setjmp_event`, rewind events
  - throw/unwind events
  - `warning_event`
- Supporting structure `critical_state` for call/return descriptions tied to state machines.

## Control Flow
- Mostly declarative, with some inline trivial implementations.
- The design expects each subclass to provide `print_desc`, optionally override `get_meaning`, and sometimes override `prepare_for_emission` or `get_program_state`.

## Dependencies
- GCC diagnostic-path APIs, logical locations, digraph support, and SARIF-related hooks.
- Analyzer state, event-location info, program state, state machines, supergraph edges, and pending-diagnostic interfaces.

## Integration Points
- `checker-path.h` stores `checker_event` pointers and exposes them as the analyzer path.
- `checker-event.cc` implements the behavior declared here.
- Pending diagnostics, state transitions, and graph emission all speak through this event abstraction.

## Risks
- The hierarchy is broad and semantically dense, making it easy for new event types to miss required overrides or consistency rules.
- Because event objects cross diagnostic, graph, and SARIF concerns, interface churn here has wide blast radius.

## Test/Build Signals
- Any mismatch between declarations and event implementation surfaces quickly in analyzer path generation or compile errors.
- Event granularity suggests extensive indirect regression coverage through analyzer warning tests.
