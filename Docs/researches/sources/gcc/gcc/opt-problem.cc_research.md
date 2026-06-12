# Research: sources/gcc/gcc/opt-problem.cc

## Purpose
Implements rich diagnostic capture for missed-optimization reporting. It records the first concrete failure reason as an `opt_problem`, lets callers propagate that failure as cheap wrapper values, and later re-emits the stored message at a more useful summary point.

## Important APIs/data structures
- `opt_problem::opt_problem`, `emit_and_clear`, and singleton `s_the_problem`.
- Wrapper classes declared in the header are exercised here through `opt_result`.
- `optinfo`, `dump_context`, `dump_pretty_printer`, and `dump_location_t` carry both user-facing and implementation-location context.
- Selftests: `test_opt_result_success`, `test_opt_result_failure_at`.

## Control flow
Constructing an `opt_problem` requires `dump_enabled_p()`. The constructor deletes any prior singleton, installs itself, dumps the source location immediately, formats the message into an `optinfo`, and stores the rendered items for later replay. `emit_and_clear` emits the retained `optinfo`, deletes the singleton, and clears global state.

Under `CHECKING_P`, selftests simulate success and failure paths with dumping on/off and with different dump-priority filters. They validate boolean behavior, singleton propagation, retained dump items, and re-emission semantics.

## Dependencies
- GCC dump infrastructure and optimization info classes.
- GIMPLE and location machinery for test cases.
- Selftest framework and `temp_dump_context`.

## Integration points
This file underpins the wrapper API in `opt-problem.h`, which vectorizer and other optimization passes can use instead of hand-written `dump_printf_loc` failures. It connects low-level failure sites to higher-level optimization summaries without changing the wrapper object ABI.

## Risks
- The singleton design is cheap but global; nested or concurrent failure tracking would be fragile.
- Behavior intentionally changes when dumps are disabled, so callers must treat wrappers as logical success/failure first and diagnostics second.
- Re-emission order and filtering depend on dump-context semantics, making regressions easy if dump APIs change.

## Test/build signals
Strong local signal: compiled selftests cover success/failure propagation and dump filtering. Runtime relevance is tied to `-fopt-info` and dump-file behavior rather than code generation.
