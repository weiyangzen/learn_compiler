# Research: sources/gcc/gcc/sancov.cc

## Purpose
This file implements GCC's sanitizer-coverage instrumentation pass for fuzzing-oriented code coverage. It injects calls to `__sanitizer_cov_*` builtins at basic-block entries, comparisons, and switch statements according to `flag_sanitize_coverage`.

## Important APIs/data structures
- `instrument_comparison` selects the correct coverage builtin for integer or floating-point comparisons, including `trace_const_cmp*` when exactly one integral operand is constant.
- `instrument_switch` builds a static case-value array and emits a call to `__sanitizer_cov_trace_switch`.
- `sancov_pass` walks GIMPLE basic blocks and statements, inserting instrumentation where requested.
- `template <bool O0> class pass_sancov` wraps the pass in GCC's `gimple_opt_pass` framework.
- Factories `make_pass_sancov` and `make_pass_sancov_O0` expose optimized and `-O0` variants.

## Control flow
- `sancov_pass` starts by calling `initialize_sanitizer_builtins()`.
- If `SANITIZE_COV_TRACE_PC` is enabled, it inserts a trace call near the beginning of every non-empty basic block.
- If `SANITIZE_COV_TRACE_CMP` is enabled, it scans each statement:
  - `GIMPLE_ASSIGN` with comparison RHS routes to `instrument_comparison`.
  - `GIMPLE_ASSIGN` with `COND_EXPR` and comparison condition also routes to `instrument_comparison`.
  - `GIMPLE_COND` instruments its operands directly.
  - `GIMPLE_SWITCH` routes to `instrument_switch`.
- `instrument_comparison` normalizes operand types, emits casts when needed, swaps operands so constant-on-left form is respected for const-cmp hooks, and inserts the call before the original statement.
- `instrument_switch` serializes switch metadata into a static readonly array, finalizes the declaration, and passes both the converted index and array address to the runtime hook.
- `pass_sancov::gate` runs only when `sanitize_coverage_p(fun->decl)` is true and, for the `O0` variant, only when optimization is disabled.

## Dependencies
- Pulls in GCC middle-end infrastructure: GIMPLE builders/iterators, CFG APIs, tree folding, builtin lookup, varpool finalization, and sanitizer support via `asan.h`.
- Depends on builtin identifiers such as `BUILT_IN_SANITIZER_COV_TRACE_PC`, `...CMP1`, `...CMPD`, and `...TRACE_SWITCH`, which are declared in `sanitizer.def`.

## Integration points
- Integrates into GCC's pass pipeline through `make_pass_sancov` and `make_pass_sancov_O0`.
- Relies on sanitizer builtin initialization and the sanitizer-coverage runtime entry points.
- Produces inserted calls that later lowering and code generation stages must preserve and emit.

## Risks
- Instrumentation assumes integer comparison widths above 4 bytes can be treated as 8-byte hooks; unusual integer modes depend on that fallback being acceptable.
- `instrument_switch` only handles switch index types up to 8 bytes and silently skips larger or unknown-width indexes.
- Added static case arrays increase IR size and may affect compile-time or object-size characteristics on large switches.
- Instrumentation is inserted before original statements, so location handling and SSA updates must remain consistent with later passes.

## Test/build signals
- Pass metadata requires `PROP_cfg` and requests `TODO_update_ssa`, which is a strong build-time signal that it mutates GIMPLE in SSA-sensitive ways.
- Correct integration depends on sanitizer coverage builtins existing in `sanitizer.def`.
- There are no file-local selftests; validation is primarily through pass execution in instrumented compiler builds.
