# Research: sources/gcc/gcc/analyzer/sm.cc

## Purpose
`sm.cc` provides the shared implementation behind the analyzer state-machine framework declared in `sm.h`. It implements generic state serialization and dumping, utility predicates for pointer-typed values, `sm_context::get_old_region_model`, and the `make_checkers` factory that assembles the enabled analyzer checkers.

## Important APIs/Data Structures
- `any_pointer_p(tree)` and `any_pointer_p(const svalue *)` centralize pointer/reference detection used by multiple checkers when interpreting comparisons and dereferences.
- `state_machine::state` implements `dump_to_pp` and `to_json`, giving every checker state a printable and JSON form.
- `state_machine` implements constructor-time creation of the implicit `start` state, `add_state`, `get_state_by_name`, `dump_to_pp`, `to_json`, and no-op state-graph hooks.
- `sm_context::get_old_region_model()` extracts the prior `region_model` from `get_old_program_state()`.
- `make_checkers(logger *)` constructs the checker list and filters it through `flag_analyzer_checker`.

## Control Flow
- `any_pointer_p` inspects either a `tree` type or an `svalue` type and returns a conservative boolean; the `svalue` version short-circuits if type information is absent.
- `state_machine::state::to_json` renders via a temporary pretty-printer so custom state subclasses can override `dump_to_pp` and still reuse JSON generation.
- The `state_machine` constructor initializes `m_next_state_id` and immediately allocates the canonical `start` state, so all derived state machines inherit a stable zero-ish baseline state model.
- `make_checkers` first builds a linked list of all standard analyzers, conditionally appends the pattern-test checker when checker selection is explicitly enabled, then optionally removes all non-matching checkers if `flag_analyzer_checker` names a specific checker.

## Dependencies
- Pulls in analyzer internals such as `program-state.h`, `store.h`, `svalue.h`, and `pending-diagnostic.h`.
- Uses GCC pretty-printing and JSON support for dumps and machine-readable output.
- Depends on factory functions defined in separate checker translation units such as `sm-malloc.cc`, `sm-file.cc`, `sm-taint.cc`, `sm-sensitive.cc`, and `sm-signal.cc`.

## Integration Points
- This file is the runtime entry point that connects the generic state-machine layer to concrete checkers via `make_checkers`.
- The `to_json` and `dump_to_pp` helpers feed debugging, diagnostics, and any consumer that wants checker-state visualization.
- `get_old_region_model` is a convenience bridge used by checker hook implementations that need to inspect prior symbolic memory state.

## Risks
- Checker enablement is partly flag-driven; if `flag_analyzer_checker` filtering is misused, expected checkers silently disappear from runs.
- `get_state_by_name` hard-aborts with `gcc_unreachable()` when a name is missing, which is acceptable for selftests but hostile to malformed external use.
- The no-op default implementations for state-graph hooks mean a checker must opt in explicitly or state-graph output will under-report checker-specific semantics.

## Test/Build Signals
- Wrapped in `#if ENABLE_ANALYZER`, so analyzer-disabled builds exclude it entirely.
- `get_state_by_name` is explicitly described as selftest support.
- The factory wiring is indirectly validated by checker-specific selftests and by any analyzer run that selects checkers through `flag_analyzer_checker`.
