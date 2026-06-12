# Research: sources/cargo/tests/testsuite/source_replacement.rs

## Purpose
This file tests Cargo’s `[source]` replacement behavior, especially how replacement registries interact with auth tokens, explicit registry selection, publish/yank flows, and directory/URL-backed replacements.

## Important APIs/Data Structures
- `setup_replacement(config: &str) -> TestRegistry`: writes `.cargo/config.toml` and builds a mock crates.io registry.
- `RegistryBuilder`, `TestRegistry`, `Package`, and `project()` test fixtures.
- Config snippets for `[source.crates-io] replace-with = ...`, `[registry] default = ...`, and directory sources.

## Control Flow
Tests first establish replacement configuration, then execute targeted commands like `publish`, `yank`, `check`, or `build`. The scenarios cover token isolation between original and replacement registries, ambiguity when no `--registry` is given, default registry resolution, publish verification using replacement sources, URL-backed replacement registries, and missing-package diagnostics for empty vendored directories.

## Dependencies
- `std::fs`.
- `crate::prelude::*` and `crate::utils::cargo_process`.
- `cargo_test_support::registry::{Package, RegistryBuilder, TestRegistry}` plus `paths`, `project`, `str`, and `t`.

## Integration Points
- Exercises Cargo registry configuration loading from `.cargo/config.toml`.
- Touches publish/yank command routing, dependency download/verification, and source lookup error reporting.
- Validates that crates.io replacement affects dependency resolution but not endpoint selection for crates.io publishing.

## Risks
- Registry/source replacement is configuration-heavy and easy to regress in subtle ways, especially around auth propagation.
- Publish behavior depends on correctly separating “where to verify dependencies” from “where to upload the crate”.

## Test/Build Signals
- Successful cases assert expected index update labels and publish/yank/download logs.
- Failure cases use status `101` for ambiguous registry selection, undefined defaults, and empty directory sources.
- Security-sensitive tests rely on absence of auth misrouting rather than only positive success.
