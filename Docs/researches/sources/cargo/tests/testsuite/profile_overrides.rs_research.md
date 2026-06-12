# Research: sources/cargo/tests/testsuite/profile_overrides.rs

## Purpose
This file focuses on profile overrides: `build-override` settings and per-package profile settings. It verifies allowed and forbidden fields, package-spec matching, precedence across override classes, proc-macro/build-script behavior, and workspace-specific warning suppression.

## Important APIs/Data Structures
- Profile sections under test include `[profile.dev.package.<spec>]`, `[profile.dev.package."name:version"]`, `[profile.dev.package."*"]`, and `[profile.dev.build-override]`.
- `basic_lib_manifest` and `basic_manifest` create local crates and workspace members for profile-resolution experiments.
- Registry `Package` is used where external dependencies are needed, such as the proc-macro shared dependency and build-override sharing test.
- Verbose rustc output is the main observable artifact for selected settings like `opt-level`, `codegen-units`, `debug`, and `debug-assertions`.

## Control Flow
The file starts with the simple happy path: package `bar` gets a higher opt level than the root crate. It then explores diagnostics for unmatched package specs and invalid settings like `panic`, `lto`, `rpath`, or nested `package` sections. `profile_override_hierarchy` is the central precedence test: it builds a workspace plus an out-of-workspace dependency to prove the ordering among root profile settings, package-specific overrides, wildcard overrides, and build overrides. The later tests refine package matching with explicit and partial versions, verify different versions of the same package can receive different overrides, and show that proc-macros and their dependencies are treated as build-override units when appropriate. The file closes with workspace noise suppression and a complex shared-dependency case where the same crate is built twice under normal and build-override contexts and must expose different cfg/debug behavior accordingly.

## Dependencies
- `crate::prelude::*` for the harness.
- `cargo_test_support::{basic_lib_manifest, basic_manifest, project, str}` for fixture creation.
- `cargo_test_support::registry::Package` for registry-backed override scenarios.

## Integration Points
- Profile override matching against resolved package IDs and versions.
- Build-script and proc-macro compilation paths, which consume `build-override` settings.
- Workspace member vs non-workspace dependency classification.
- Diagnostic/help text for ambiguous or unmatched profile package specs.

## Risks
- Override precedence is subtle and spans several categories; small implementation changes can swap which setting wins.
- Proc-macro and build-script units often have separate compilation modes, making them easy places for overrides to be misapplied.
- The shared build-override test protects against reusing artifacts across incompatible debug settings, which would be a correctness bug rather than a cosmetic issue.
- Warning suppression in partial workspace builds can regress if Cargo evaluates overrides too early or against the full workspace graph.

## Test/Build Signals
- Success-path tests assert the presence or absence of exact rustc flags in verbose output.
- Diagnostic tests distinguish hard semantic errors from warnings about unmatched specs.
- The final `build_override_shared` test executes compiled code that asserts different cfg/debug conditions, giving runtime proof that normal and build-override builds stayed separate.
