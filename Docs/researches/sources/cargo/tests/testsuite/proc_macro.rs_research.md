# Research: sources/cargo/tests/testsuite/proc_macro.rs

## Purpose
This file is Cargo's proc-macro integration suite. It verifies crate-type discovery, build/test/doc flows for proc-macro crates, manifest warnings around deprecated or redundant keys, and build graph behavior when proc-macros are shared across workspace roles.

## Important APIs/Data Structures
- Synthetic proc-macro crates are created by writing `[lib] proc-macro = true` or `crate-type = ["proc-macro"]` in `Cargo.toml`.
- The fixture code imports `proc_macro::TokenStream` and defines `#[proc_macro]` or `#[proc_macro_derive(...)]` entry points.
- `project().at(...)` is used heavily to build sidecar proc-macro crates adjacent to the main package.
- `p.cargo("check" | "build" | "run" | "test" | "doc")` covers the different Cargo pipelines that must understand proc-macro crates.

## Control Flow
The first tests prove that Cargo discovers proc-macro dependencies early enough for cfg-based target dependency selection and that a no-op derive macro can be checked twice without churn. `impl_and_derive` extends that into a real build/run scenario where a derive macro injects trait and constructor implementations into the consuming crate. The middle of the file checks proc-macro doctests and test execution, demonstrates that `crate-type = ["proc-macro"]` behaves like `proc-macro = true`, and validates warnings for redundant `crate-type` usage or obsolete keys like `lib.plugin`. The last tests cover error handling for mixed crate types, extern-prelude access to `proc_macro` in edition 2018, and a workspace scenario where the same proc-macro crate is used as both a build-dependency and a normal dependency but should still be compiled only once.

## Dependencies
- `crate::prelude::*` for harness behavior.
- `cargo_test_support::{project, str}` for fixtures and snapshots.
- Standard Rust proc-macro support through `extern crate proc_macro;` in generated fixture code.

## Integration Points
- Manifest parsing of `[lib] proc-macro = true` and `crate-type`.
- rustdoc/doctest support for proc-macro crates.
- Build graph construction when proc-macros appear in target-specific dependencies, build-dependencies, or shared workspace members.
- Warning and error diagnostics for deprecated manifest patterns.

## Risks
- Proc-macro handling crosses Cargo, rustc, and rustdoc, so regressions can appear in only one pipeline.
- The built-once workspace test is a guard against duplicate compilation/fingerprint bugs when features differ by edge.
- Warning snapshots are fragile if Cargo changes wording around `crate-type` recommendations.
- The target-cfg discovery test protects a subtle ordering issue: dependency probing must happen before Cargo finalizes crate types.

## Test/Build Signals
- Success cases include normal `check`, `build`, `run`, `test`, and `doc` output, plus runtime stdout for generated code.
- Doctest sections in stdout are a strong signal that rustdoc sees the crate as a proc-macro library correctly.
- Warning tests assert precise manifest diagnostics, while the mixed crate-type case requires a hard manifest parse failure.
