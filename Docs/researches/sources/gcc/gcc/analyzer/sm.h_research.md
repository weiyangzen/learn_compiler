# Research: sources/gcc/gcc/analyzer/sm.h

## Purpose
`sm.h` defines the analyzer’s generic state-machine abstraction. It specifies how checker state is represented, how checker logic is invoked from the engine, and how checkers request transitions, warnings, and custom graph behavior.

## Important APIs/Data Structures
- `state_machine` is the abstract base for API misuse checkers.
- `state_machine::state` is the immutable per-checker state object identified by name and numeric id.
- `state_machine::state_t` is the canonical pointer alias used throughout the analyzer for checker states.
- Core virtual hooks include `on_stmt`, `on_phi`, `check_call_preconditions`, `on_condition`, `on_bounded_ranges`, `on_pop_frame`, `can_purge_p`, `on_leak`, `reset_when_passed_to_unknown_fn_p`, and `maybe_get_merged_states_nonequal`.
- `sm_context` is the engine-facing callback interface used by checkers to query current state, set next state, emit diagnostics, manage global checker state, clear per-svalue state, and trigger custom transitions.
- `custom_transition` is the escape hatch for nonlocal control-flow effects such as synthetic callback/signal edges.
- The header also exposes checker factories such as `make_malloc_state_machine` and `make_signal_state_machine`.

## Control Flow
- Derived state machines allocate states during construction, typically by calling `add_state` or `add_custom_state`.
- During analysis, the engine dispatches statement-level and condition-level events into the relevant virtual hooks.
- Checkers use `sm_context::on_transition` for guarded state changes: the helper reads current state and only writes the requested next state if the source state matches.
- The purge/leak lifecycle is two-step: `can_purge_p` determines whether state may be discarded, and `on_leak` allows a checker to produce a diagnostic when non-purgeable state is lost.
- Merge behavior is conservative by default: equal states merge, non-equal states do not unless a checker overrides `maybe_get_merged_states_nonequal`.

## Dependencies
- Declares against analyzer-local types such as `svalue`, `sm_state_map`, `extrinsic_state`, `program_state`, `analyzer_state_graph`, `call_details`, and `frame_region`.
- Uses GCC tree and pretty-printer infrastructure through included analyzer headers.

## Integration Points
- This is the contract between the exploded-graph engine and all checker implementations in files like `sm-file.cc`, `sm-malloc.cc`, `sm-taint.cc`, and `sm-signal.cc`.
- `sm_context` exposes the minimal mutation/query surface that concrete checker implementations depend on.
- State-graph hooks let individual checkers enrich external visualizations or SARIF/state exports.

## Risks
- The interface is intentionally broad; a checker can encode subtle policy in many hooks, so framework changes can produce checker regressions if a hook contract shifts.
- `state_t` is pointer-based identity, which is efficient but means state uniqueness and lifetime must remain owned by the checker instance.
- Incorrect `can_purge_p` or merge implementations can directly affect false-positive/false-negative rates and exploded-node growth.

## Test/Build Signals
- Entire header is guarded by `#if ENABLE_ANALYZER`.
- The presence of `get_state_by_name` and public factory declarations indicates expected use by selftests and checker registration code.
- Comments document intended semantics for inheritance, purging, and unknown-function behavior, which act as design-time invariants for future checker additions.
