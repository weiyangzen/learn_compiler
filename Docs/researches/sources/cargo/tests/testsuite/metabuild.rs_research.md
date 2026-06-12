# Research: sources/cargo/tests/testsuite/metabuild.rs

## Purpose
This file is the main testsuite for Cargo's unstable `metabuild` feature, where declarative `metabuild` entries synthesize build-script behavior from build-dependency crates exposing a `metabuild()` function. It validates feature gating, manifest-shape errors, optional and renamed metabuild deps, freshness, links environment, config overrides, workspace behavior, metadata visibility, multiple package versions, external registry deps, and JSON message-format artifacts.

## Important APIs and Data Structures
The suite uses `basic_project()` as a reusable two-metabuild-dependency fixture and pulls in `Project`, `basic_manifest`, `basic_lib_manifest`, `project`, `registry::Package`, `rustc_host`, `is_coarse_mtime`, and `str!`. Important manifest structures are `cargo-features = ["metabuild"]`, `package.metabuild = [...]`, `[build-dependencies]`, and `.cargo/config.toml` overrides for `links`. The generated metabuild sources under `target/.metabuild/` are an important artifact checked explicitly.

## Control Flow
The tests begin with feature-gating and manifest validation errors, then prove the basic happy path where metabuild deps print output through `metabuild()`. Mid-file cases cover optional build deps, renamed library targets, freshness on repeated builds, injected `CARGO_MANIFEST_LINKS`, skipping metabuild when a target-specific override satisfies `links`, workspace execution across multiple members, metadata output filtering, and coexistence of two metabuild packages with the same crate name but different versions. The tail exercises registry-published metabuild dependencies and `--message-format=json`, both for successful generated custom-build artifacts and for compile failures when a metabuild crate stops providing `metabuild()`.

## Dependencies
This file depends on the testsuite prelude, Cargo test support project and registry builders, coarse-mtime detection, and nightly `metabuild` support via `masquerade_as_nightly_cargo`. It also relies on Cargo's custom-build and metadata subsystems.

## Integration Points
`metabuild` sits at the boundary between manifest parsing, build-dependency resolution, generated build-script source synthesis, custom-build execution, workspace traversal, and JSON message output. This file checks all of those seams, including the fact that metadata exposes `package.metabuild` while filtering the synthetic target from user-facing package targets.

## Risks
Because the feature is unstable and implemented through generated code, there are many moving parts: manifest validation, file generation, freshness timestamps, and artifact reporting. Any change in target naming, output routing, or generated source placement can break tests and possibly external tooling that observes metabuild artifacts.

## Test/Build Signals
Signals include exact parser failures, verbose stdout lines printed from `metabuild()` functions, `[FRESH]` versus recompile behavior, counts of generated files under `target/.metabuild`, JSON-lines compiler-artifact and compiler-message events, and workspace-specific output proving the right metabuild crate runs for the right package.
