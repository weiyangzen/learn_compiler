# Research: sources/cargo/tests/testsuite/edition.rs

## Purpose
This file checks Cargo's handling of edition metadata in manifests. It validates build-script compilation under newer editions, stable-vs-nightly gating for upcoming or synthetic editions, warning behavior when `package.edition` is omitted, and the interaction between edition selection and `rust-version`.

## Important APIs/Data Structures
- `cargo::core::Edition::LATEST_UNSTABLE`: runtime probe for whether there is a currently defined next unstable edition.
- `project()` and inline manifests: create packages with explicit editions, omitted editions, `rust-version`, or `cargo-features` opt-ins.
- `basic_lib_manifest("a")`: used in the build-script test to ensure edition-aware dependency compilation still succeeds.
- `masquerade_as_nightly_cargo(...)`: enables `edition{next}`, `always_nightly`, or `unstable-editions` feature paths.
- `with_stderr_data(...)`: captures exact warnings and help text about defaulting to 2015 or requiring a newer Rust toolchain.

## Control Flow
The suite starts with a straightforward build-script case proving 2018 edition manifests work with build dependencies. It then branches into unstable-edition gating: if a next edition exists, stable Cargo must reject it unless the proper cargo feature is enabled on nightly. The remaining tests cover omitted `package.edition`, where Cargo either warns or stays quiet depending on `rust-version` compatibility, and the synthetic `edition = "future"` path, which is always gated and may emit an extra help hint derived from `rust-version`.

## Dependencies
- `crate::prelude::*`.
- `cargo::core::Edition`.
- `cargo_test_support::{basic_lib_manifest, project, str}`.

## Integration Points
This file sits at the intersection of manifest parsing, MSRV-aware diagnostics, rustc command construction (`--edition=...`), and Cargo's unstable-feature gate system. It also validates that build scripts respect the package edition context rather than being treated as a special-case compile mode.

## Risks
Edition behavior changes over time as new editions stabilize, so several tests are intentionally conditional on `Edition::LATEST_UNSTABLE`. That makes this suite temporally sensitive by design. Another risk is user-facing diagnostic drift: the warnings for omitted editions and the help hint for `rust-version` are policy-heavy and can break if messaging changes even when the underlying behavior is still correct.

## Test/Build Signals
Positive signals are successful `check` runs with the expected `rustc --edition=2015` or enabled unstable edition path, plus warnings only when Cargo believes a newer compatible edition should be recommended. Negative signals include manifest-parse failures requiring `edition{next}` or `unstable-editions`, and an extra `[HELP] foo@0.1.0 requires rust 1.90` line when `edition = "future"` is paired with a toolchain requirement.
