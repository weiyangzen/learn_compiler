# Research: sources/cargo/tests/testsuite/alt_registry.rs

## Purpose
This file is the main alternative-registry test suite for Cargo. It verifies dependency resolution, publication, metadata emission, CLI validation, sparse index handling, and config-edge-case behavior when crates come from registries other than crates.io.

## Important APIs/data structures
- `registry::alt_init()` and `RegistryBuilder`: primary fixtures for creating alternative registries with combinations of HTTP API support, sparse/http index behavior, missing API endpoints, custom names, and token configuration.
- `Package`: used to publish crates into crates.io-like and alternative registries, including cross-registry dependencies via `.dep`, `.registry_dep`, and `.alternative(true)`.
- `validate_alt_upload(...)`: verifies normalized package metadata and archive contents after publishing to an alternative registry.
- `assert_e2e()`: used for structured equality checks on lockfiles or captured build-script-like outputs.
- `git::repo(...)`: creates git repositories for mixed git/registry dependency cases.
- Config files under `.cargo/config.toml` and `$HOME/.cargo/config.toml`: the suite treats registry definitions as data inputs and mutates them directly to test parser and resolution behavior.

## Control flow
The suite progresses through several clusters. Early tests validate consumption paths: resolving direct alt-registry dependencies, transitive dependencies across the same or different registries, and mixed `path` or `git` specifications. Middle sections focus on publication rules: blocking publish to crates.io when dependencies come from other registries, allowing publish to the target alternative registry, preserving dependency metadata, and rejecting API operations when the registry has no API. Another cluster validates command-line and config correctness, including bad registry names, embedded passwords in index URLs, mutually exclusive `--registry` and `--index`, empty registry names, and unused config key warnings. Later tests inspect metadata and lockfile serialization: `cargo metadata` must preserve `registry` fields in dependency edges, sparse registries must serialize sparse sources into `Cargo.lock`, and unknown registries referenced transitively must still surface correctly in metadata after the local config entry is removed. The file ends with relative-index URL tests and cross-registry publish scenarios with transitive dependencies.

## Dependencies
- `cargo_test_support::registry::{self, Package, RegistryBuilder}` for nearly all registry fixtures.
- `cargo_test_support::publish::validate_alt_upload` for packaged-crate inspection.
- `cargo_test_support::{basic_manifest, paths, project}` for local project scaffolding.
- `cargo_test_support::git` for git dependency cases.
- `std::fs` for direct mutation of Cargo config files and credentials.
- Output helpers `str!` and `assert_e2e` for strict stderr/stdout/lockfile assertions.

## Integration points
- Exercises Cargo's registry configuration loader from workspace-local and home config files.
- Drives dependency resolution across crates.io, named alternative registries, sparse indices, and git/path fallbacks.
- Validates packaging/publish normalization, including how dependency sources are rewritten in uploaded manifests.
- Covers `cargo check`, `clean`, `publish`, `metadata`, `generate-lockfile`, `login`, `owner`, `search`, `yank`, `install`, and `update`, so it intersects both dependency resolution and registry-facing command layers.

## Risks
- The suite is broad and policy-heavy, so small user-facing wording changes in diagnostics can break many tests.
- It relies on synthetic registry infrastructure; if fixture builders diverge from real registry behavior, tests may miss production-specific failures.
- Some scenarios intentionally mutate shared config/credentials files inside the test home directory, which can create ordering sensitivity if harness isolation weakens.
- Multiple tests assert exact metadata JSON or normalized upload manifests, so schema evolution in Cargo metadata or publish payloads is a high-maintenance surface.

## Test/build signals
- Strong positive signals come from exact stderr flows such as `[UPDATING]`, `[DOWNLOADED]`, `[PACKAGED]`, `[UPLOADED]`, and `[PUBLISHED]`.
- Metadata-oriented tests use `.is_json()` and compare full JSON structures, especially `dependencies[*].registry`, `source`, and `resolve.nodes`.
- Packaging tests validate uploaded archive contents and rewritten manifest payloads, not just command success.
- Negative-path tests assert explicit failures for missing tokens, invalid URLs, unsupported API commands, invalid registry names, and invalid CLI argument combinations.
