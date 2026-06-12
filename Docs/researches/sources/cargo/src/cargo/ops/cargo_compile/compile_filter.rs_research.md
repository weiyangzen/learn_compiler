# Research: sources/cargo/src/cargo/ops/cargo_compile/compile_filter.rs

## Purpose
This file defines the target-selection filter model used by Cargo compile-like commands. It converts CLI target-selection flags into a compact representation that later drives root unit generation and special-case commands like `cargo run`.

## Important APIs/Data Structures
- `LibRule` models whether the library target is required, optional by default, or excluded.
- `FilterRule` models per-target-class selection as either `All` or a list of explicit names.
- `CompileFilter` is the main enum. `Default` means Cargo's normal implicit target selection, while `Only` encodes explicit target restrictions for libs, bins, examples, tests, and benches.
- Constructors include `from_raw_arguments`, `new`, `new_all_targets`, `all_test_targets`, `lib_only`, and `single_bin`.
- Query helpers include `need_dev_deps`, `target_run`, `is_specific`, `is_all_targets`, and `contains_glob_patterns`.

## Control Flow
The file is mostly pure data normalization. `from_raw_arguments` translates raw CLI booleans and name lists into either an all-targets filter or a specific `Only` configuration. `new` decides whether the resulting filter is actually specific; empty rules collapse back to `Default` so downstream code can preserve Cargo's normal target inference.

The filter is later consumed by `UnitGenerator`, but this file itself already encodes some behavior. `need_dev_deps` decides whether explicit target selection implies dev-dependency resolution based on the command intent. For example, tests, benches, doctests, and explicit example/test/bench selections require dev dependencies, while ordinary default builds do not.

`target_run` applies the filter to a single target for `cargo run` semantics. It dispatches by `TargetKind`, delegates non-library matching to `FilterRule::matches`, and treats library inclusion through `LibRule`. `contains_glob_patterns` exposes whether any explicit target names are glob-based, which is relevant for downstream matching logic and diagnostics.

## Dependencies
- Depends on `Target` and `TargetKind` from Cargo core.
- Uses `UserIntent` to reason about dev-dependency requirements.
- Uses `restricted_names::is_glob_pattern` to detect glob-like explicit target names.

## Integration Points
- `CompileFilter` is re-exported by `cargo_compile/mod.rs` and fed into `UnitGenerator::generate_root_units`.
- `need_dev_deps` directly influences resolver configuration in the compile pipeline.
- `target_run` is used by run-like flows to select exactly which runnable target should execute.

## Risks
- The distinction between `Default` and `Only` is semantically important. A filter with empty lists is not the same as an explicit no-target request; collapsing incorrectly would change Cargo behavior.
- `need_dev_deps` is conservative but still heuristic for some intents. If later target-selection rules expand, this helper must stay synchronized or dependency resolution can become wrong.
- Glob detection is only surfaced, not applied here; downstream consumers must keep matching behavior aligned with this representation.

## Test/Build Signals
- The file is pure logic with no I/O, so its main build signals are deterministic enum construction and boolean helper results.
- Important externally visible behaviors are whether a command resolves dev dependencies, whether `cargo run` sees a target as selected, and whether downstream code knows that glob patterns are present.
- No inline tests are present in the file; correctness is likely exercised through compile/run/test command integration tests.
