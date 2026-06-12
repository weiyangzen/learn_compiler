# Research: sources/gcc/gcc/analyzer/call-info.cc

## Purpose
This file implements the base custom-edge metadata used to describe call outcomes in the exploded graph and to convert those outcomes into diagnostic-path events.

## Important APIs/Data Structures
- `custom_edge_info` base implementations:
  - `update_state`
  - `get_dot_attrs`
  - `create_enode`
- `call_info`:
  - `print`
  - `add_events_to_path`
  - `get_call_details`
  - constructors storing callsite and resolved callee
- `succeed_or_fail_call_info::print_desc`

## Control Flow
- `custom_edge_info::update_state` forwards to `update_model` on the region model inside a `program_state`.
- `create_enode` creates or reuses an exploded node with the supplied point/state.
- `call_info::add_events_to_path` builds a small nested `custom_event` subclass at emission time so a call outcome can appear as a user-facing event in a `checker_path`.
- `get_call_details` lazily reconstructs a `call_details` object from the saved call statement.

## Dependencies
- Extensive analyzer graph/path infrastructure: `exploded_graph`, `exploded_edge`, `program_state`, `checker_path`, `pending_diagnostic`, and `state_transition`.
- `call-details.h` for reconstructing model-aware callsite helpers.

## Integration Points
- Concrete known-function outcomes subclass `call_info` and implement model updates plus descriptions.
- Diagnostic paths consume `call_info` via `add_events_to_path`, making custom call outcomes visible to users.
- DOT graph rendering uses the base dotted-red styling supplied here for custom edges.

## Risks
- `call_info` stores references to a `gcall` and resolved callee; those assumptions depend on analyzer IR object lifetime.
- The base implementation intentionally ignores `state_transition` details during event creation, which limits precision unless subclasses or diagnostics add more context elsewhere.

## Test/Build Signals
- Compiled only with `ENABLE_ANALYZER`.
- Visual graph styling and emitted custom path events are the main validation outputs.
