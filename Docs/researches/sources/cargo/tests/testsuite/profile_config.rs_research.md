# Research: sources/cargo/tests/testsuite/profile_config.rs

## Purpose
This file validates profile configuration loaded from Cargo config files rather than only from manifests. It covers unstable profile rustflags, schema validation, error provenance across layered config files, precedence between manifest and config values, named profiles defined by config, environment-driven profile definitions, and the special relationship between `test` and `dev`.

## Important APIs/Data Structures
- `.cargo/config.toml` is the primary configuration input under test.
- `cargo_util_schemas::manifest::TomlDebugInfo` appears in direct Rust-level assertions for named profile construction.
- `use super::config::GlobalContextBuilder;`, `cargo::core::profiles::Profiles`, `Workspace`, `PackageId`, `CompileKind`, and `UnitFor` are used in one test to inspect profile resolution programmatically rather than through CLI snapshots.
- `paths::home()` and `paths::root()` set up multiple config layers, including home config and workspace-root config.

## Control Flow
The suite opens with unstable `profile-rustflags`, proving that config-defined rustflags are gated unless enabled through `-Zprofile-rustflags` or `[unstable] profile-rustflags = true`. Several validation tests then exercise warnings for unused keys, schema/type errors, invalid package-profile fields, and correct file attribution when multiple config layers participate. `profile_config_all_options` checks that the full set of supported profile fields actually reaches rustc in a release build. The back half focuses on precedence and construction: config package overrides beat manifest overrides, unknown package overrides should not warn, mixed-type values across config layers should resolve cleanly, named profiles can be assembled from both manifest and config inheritance chains, environment variables can define a named profile on the fly, and `cargo test` continues to derive its effective settings from `dev`.

## Dependencies
- `crate::prelude::*` for the standard harness.
- `cargo_test_support::{basic_lib_manifest, paths, project, str}` for fixture generation and assertions.
- Registry `Package` is used for tests involving external dependencies under the `test` profile.
- Internal Cargo core types are imported only for the direct named-profile introspection test.

## Integration Points
- Config loading and merge order across project config, home config, and environment variables.
- Profile schema validation and diagnostics.
- Rustc invocation generation for profile fields such as `opt-level`, `debug`, `panic`, `incremental`, and `rustflags`.
- The `Profiles` core subsystem, including named-profile inheritance and build/package overrides.
- CLI `--profile=...` plus `cargo test`'s special profile behavior.

## Risks
- Config/manifest precedence rules are subtle and easy to regress when profile loading is refactored.
- The direct `Profiles::new` test reaches into internal Cargo APIs, so internal representation changes can break it even if CLI behavior still works.
- Layered config diagnostics must preserve the origin path of errors; losing that context makes debugging much harder.
- Unstable `profile-rustflags` gating needs to stay consistent between CLI flags and `[unstable]` config settings.

## Test/Build Signals
- Many tests assert exact rustc flags in verbose output, which is the clearest signal that profile fields propagated correctly.
- Validation failures intentionally distinguish parse/type errors from semantic profile-invalid errors.
- The named-profile introspection test uses direct `assert_eq!` checks on resolved profile fields, making it a logic test rather than only a snapshot test.
- The `test_with_dev_profile` case checks both stderr and absence of `-C debuginfo=0`, confirming the special `test`/`dev` inheritance rule.
