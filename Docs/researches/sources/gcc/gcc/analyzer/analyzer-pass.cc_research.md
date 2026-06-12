# Research: sources/gcc/gcc/analyzer/analyzer-pass.cc

## Purpose
This file registers the analyzer as a GCC IPA pass and provides the pass-manager entrypoint that turns `-fanalyzer` into a call to the analyzer engine.

## Important APIs/Data Structures
- `pass_data_analyzer`: GCC `pass_data` describing the pass kind, name, timer ID, and required properties.
- `class pass_analyzer : public ipa_opt_pass_d`:
  - `gate(function *)`
  - `execute(function *)`
- `make_pass_analyzer(gcc::context *)`: pass factory.
- `sorry_no_analyzer()`: fallback diagnostic when GCC was built without analyzer support.

## Control Flow
- The pass manager constructs `pass_analyzer` through `make_pass_analyzer`.
- `gate` checks `flag_analyzer` so the pass runs only when the user enabled `-fanalyzer`.
- `execute` dispatches to `ana::run_checkers()` when `ENABLE_ANALYZER` is compiled in.
- Analyzer-disabled builds emit a `sorry` diagnostic instead of silently doing nothing.

## Dependencies
- GCC pass-manager APIs from `tree-pass.h`.
- Analyzer engine entrypoint from `analyzer/engine.h`.
- Global flag and diagnostic support from common analyzer/GCC headers.

## Integration Points
- This is the main bridge from GCC optimization/pass scheduling into analyzer execution.
- The pass requires SSA form (`PROP_ssa`), so it assumes earlier GCC passes already established that representation.
- User-facing flag behavior combines compile-time `ENABLE_ANALYZER` and runtime `flag_analyzer`.

## Risks
- The pass is intentionally thin; any future preconditions beyond SSA must be enforced elsewhere.
- If pass ordering changes in GCC, analyzer assumptions about available IR properties could break here indirectly.

## Test/Build Signals
- `gate` provides an immediate runtime check that `-fanalyzer` toggles the pass.
- In analyzer-disabled builds, `sorry_no_analyzer` is a direct negative-path signal.
