# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-arch-tune-2.c

## Purpose
This file is a GCC `s390` testsuite case for function-specific target selection. It verifies that `__attribute__((target(...)))` and `#pragma GCC target` correctly override the translation unit baseline `-march=z13 -mtune=z10`, and that combined `arch=` and `tune=` clauses produce the expected effective pair. The test is specifically about interaction between architecture and tuning settings rather than runtime behavior.

## Important APIs/Data Structures
- `__attribute__((target("arch=...")))`, `__attribute__((target("tune=...")))`, and combined strings such as `target("arch=zEC12,tune=z196")` are the main API surface under test.
- `#pragma GCC target ("...")` applies the same option language lexically to following declarations until `#pragma GCC reset_options`.
- `dg-options` enables `-mdebug`, which causes the backend to emit compact option markers into assembly comments. The test then matches those markers with `dg-final { scan-assembler ... }`.
- The file’s effective “data structure” is a matrix of tiny no-body functions (`fn_p0_*`, `fn_pa_*`, `fn_pt_*`, `fn_pat_*`, `fn_pta_*`) whose names encode which pragma region they belong to.

## Control Flow
- Compilation starts with a global baseline of `march=z13` and `mtune=z10`, expected to appear as `ar7` and `tu4`.
- The first block has no active pragma and checks plain attribute overrides: arch-only, tune-only, and both together in both textual orders.
- Later blocks activate pragma scopes for `arch=z9-ec`, `tune=z9-109`, `arch=z9-ec,tune=z9-109`, and `tune=z9-109,arch=z9-ec`.
- Within each pragma scope, per-function attributes selectively override only the named dimension. For example, a pragma-provided `arch=` remains in effect when an attribute changes only `tune=`.
- `#pragma GCC reset_options` terminates each scope so the next section starts from the command-line baseline again.

## Dependencies
- DejaGnu directives: `dg-require-effective-target target_attribute`, `dg-options`, and repeated `dg-final scan-assembler` checks.
- GCC `s390` backend support for `target` attributes, `#pragma GCC target`, and `-mdebug` option marker emission.
- No project-local headers, helper functions, or runtime libraries are involved.

## Integration Points
- Integrates with the GCC testsuite driver as an assemble-only validation of backend option propagation.
- Exercises the parser and merger logic that combines command-line defaults, active pragma state, and per-function attributes.
- Uses recognizable backend debug markers:
  `ar3/ar6/ar7` for architecture choices and `tu2/tu4/tu5` for tuning choices.

## Risks
- The test assumes the numeric debug markers remain stable for the selected `s390` CPUs. Backend refactoring that renames or removes these markers will break the test even if semantic behavior is still correct.
- Because functions are empty, the file validates option state recording rather than generated instruction quality.
- The case is narrowly scoped to `arch` and `tune`; it does not cover diagnostics for invalid combinations or interactions with optimization levels.

## Test/Build Signals
- Positive signal: assembly contains `fn:<name> arN` and `fn:<name> tuN` pairs matching the expected source-level override.
- Baseline signals: `fn_p0_1` should stay at `ar7` and `tu4`, reflecting `-march=z13 -mtune=z10`.
- Override signals: `arch=zEC12` maps to `ar6`, `tune=z196` maps to `tu5`, and pragma `arch=z9-ec,tune=z9-109` maps to `ar3` and `tu2`.
- Build mode is governed by `dg-options "-mdebug -march=z13 -mtune=z10"` and `dg-require-effective-target target_attribute`; there is no explicit `dg-do`, so this runs under the default compilation mode for the testsuite harness.
