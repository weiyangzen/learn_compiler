# Research: sources/cargo/tests/testsuite/advanced_env.rs

## Purpose
This file is a focused regression test for the unstable `-Zadvanced-env` feature. It checks that Cargo can populate `[source]` configuration from environment variables, specifically replacing crates.io with a local registry source.

## Important APIs/data structures
- `project()`: builds a temporary package under test with a dependency on `somedep`.
- `cargo_test_support::registry::Package`: used to publish `somedep` into a local registry fixture.
- `paths::root().join("registry")`: locates the test registry directory that becomes the environment-provided local registry.
- `Execs` methods chained from `p.cargo("check -Zadvanced-env")`: `masquerade_as_nightly_cargo`, `env`, and `run` express the full scenario.

## Control flow
The single test `source_config_env` creates a minimal crate, publishes `somedep` as a local package, computes the registry path, and runs `cargo check -Zadvanced-env`. Before execution it injects `CARGO_SOURCE_crates-io_REPLACE_WITH=my-local-source` and `CARGO_SOURCE_my-local-source_LOCAL_REGISTRY=<path>`, then asserts the command completes successfully. The test therefore validates end-to-end environment decoding rather than any individual parser in isolation.

## Dependencies
- `crate::prelude::*` for the Cargo test harness macros and command helpers.
- `cargo_test_support::{paths, project, registry::Package}` for fixture creation and registry publishing.
- Nightly gating via `masquerade_as_nightly_cargo(&["advanced-env"])`.

## Integration points
- Connects Cargo's environment-variable config loader with source replacement logic for registries.
- Depends on local registry fixture generation from `cargo_test_support`.
- Exercises the same dependency resolution path a user would trigger when overriding crates.io in configuration, but feeds the config solely through `CARGO_SOURCE_*` variables.

## Risks
- Coverage is intentionally narrow: it proves one happy-path source replacement but not malformed values, missing paths, or precedence interactions with config files.
- The test assumes environment-key naming conventions remain stable; any rename in Cargo's config key normalization would break it.
- Because it validates via successful command completion only, subtle behavioral regressions could slip through if Cargo resolves from an unintended source with the same package contents.

## Test/build signals
- The sole success signal is that `cargo check -Zadvanced-env` completes after nightly masquerading and environment injection.
- `Package::publish()` and the constructed local registry path are implicit fixture-build signals that the dependency source exists before Cargo runs.
- There are no explicit stderr assertions, so this test behaves more like a smoke test than a fine-grained output contract.
