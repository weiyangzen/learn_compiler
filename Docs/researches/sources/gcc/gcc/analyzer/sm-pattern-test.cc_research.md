# Research: sources/gcc/gcc/analyzer/sm-pattern-test.cc

## Purpose
`sm-pattern-test.cc` provides a minimal checker used for DejaGnu/analyzer testing. It is not a production bug detector; instead it verifies that condition-pattern matching reaches checker hooks and can emit diagnostics for recognized comparisons.

## Important APIs/Data Structures
- `pattern_test_state_machine` derives from `state_machine` but declares no custom states beyond the inherited `start`.
- `pattern_match` is a compact `pending_diagnostic` subclass that stores `lhs`, comparison opcode, and constant rhs.
- `make_pattern_test_state_machine(logger *)` is the factory used by the checker registry when explicit checker selection is enabled.

## Control Flow
- `on_stmt` always returns `false` and performs no statement-specific tracking.
- `on_condition` is the sole active hook: if the rhs `svalue` can be resolved to a constant and the lhs can be converted into a diagnostic tree, it emits a `pattern_match` warning describing the comparison.
- `can_purge_p` always returns `true`, reflecting that this checker does not retain meaningful long-lived state.
- The checker is only added by `make_checkers` in `sm.cc` when `flag_analyzer_checker` is active, which keeps the test-only warnings out of normal analyzer runs.

## Dependencies
- Uses the generic state-machine framework from `sm.h` plus `pending-diagnostic.h`, `region-model.h`, and `store.h`.
- Depends on GCC opcode pretty-printing via `op_symbol_code`.

## Integration Points
- Exists primarily to validate framework behavior, especially `on_condition` dispatch and diagnostic emission.
- Controlled by analyzer flag plumbing rather than always-on registration.

## Risks
- Because it warns on any comparison against a constant, enabling it outside targeted tests would generate intentionally noisy diagnostics.
- It exercises only a narrow slice of the state-machine API, so it is useful for pattern-dispatch validation but not for broader lifecycle semantics.

## Test/Build Signals
- Guarded by `ENABLE_ANALYZER`.
- File comments explicitly tie it to DejaGnu tests.
- Its opt-in registration path through `flag_analyzer_checker` is itself a signal that this checker is designed for test harnesses rather than end users.
