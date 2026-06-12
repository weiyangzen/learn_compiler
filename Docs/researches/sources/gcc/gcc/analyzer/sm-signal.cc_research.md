# Research: sources/gcc/gcc/analyzer/sm-signal.cc

## Purpose
`sm-signal.cc` implements an experimental checker for unsafe function calls made from signal handlers. Its design models signal-handler registration as a custom control-flow transition and then warns when async-signal-unsafe functions are called in that synthetic handler context.

## Important APIs/Data Structures
- `signal_state_machine` uses global checker state rather than per-value state, with explicit states `in_signal_handler` and `stop`.
- `signal_unsafe_call` is the diagnostic type and can suggest `_exit` as a replacement for `exit`.
- `signal_delivery_edge_info_t` is custom exploded-edge metadata that purges the region model, pushes the handler frame, and annotates the diagnostic path with signal delivery text.
- `register_signal_handler` is a `custom_transition` that synthesizes a new function-entry node for the registered handler and sets the checker’s global state to `in_signal_handler`.
- `get_async_signal_unsafe_fns()` and `signal_unsafe_p()` define the unsafe callee set.

## Control Flow
- In normal global `start` state, `on_stmt` looks for `signal(handler)` registrations. If the second argument is the address of a `FUNCTION_DECL`, it triggers `register_signal_handler` via `sm_context::on_custom_transition`.
- The custom transition creates an analyzer edge into the handler function with an empty call string, purges prior memory state, and marks the destination node as being inside a signal handler.
- Once global state is `in_signal_handler`, subsequent calls are checked with `signal_unsafe_p`; matching calls emit `signal_unsafe_call`.
- `can_purge_p` always returns `true` because the meaningful context is represented as global state on synthetic control-flow rather than retained per-value ownership.

## Dependencies
- Uses analyzer graph/path infrastructure including `exploded-graph.h`, `checker-path.h`, `diagnostic-manager.h`, `supergraph.h`, and `program-state.h`.
- Pulls in GCC CFG, cgraph, and shortest-path related headers to reason about handler entry and call structure.
- Uses `function_set` for a sorted, lookup-friendly unsafe-function table.

## Integration Points
- Registered through `make_signal_state_machine(logger *)` and included by `sm.cc`.
- Exercises the `custom_transition`/`sm_context::on_custom_transition` extension path defined in `sm.h`.
- Mutates `region_model` through `update_model_for_signal_handler`, coupling checker control-flow modeling with memory-state reset semantics.

## Risks
- Signal delivery is modeled as a synthetic call edge with a fresh region model; this is useful for isolation but may miss interactions with partially preserved process state.
- The async-signal-unsafe list is intentionally incomplete and marked TODO, so coverage is partial.
- Only `signal()` registration is matched in the inspected code; alternative registration APIs would be invisible unless handled elsewhere.

## Test/Build Signals
- Guarded by `ENABLE_ANALYZER`.
- Contains `CHECKING_P` selftests (`analyzer_sm_signal_cc_tests`) that assert the unsafe-function table remains sorted and sane.
- The explicit custom-edge/path event text suggests dedicated path-based analyzer tests likely depend on this behavior.
