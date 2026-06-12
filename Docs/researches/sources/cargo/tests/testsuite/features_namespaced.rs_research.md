# Research: sources/cargo/tests/testsuite/features_namespaced.rs

## Purpose
This file tests Cargo's namespaced feature syntax, especially `dep:`-prefixed optional dependency activation and the interaction between explicit dependency activation and traditional `crate/feature` notation. It covers parser diagnostics, implicit-feature suppression, CLI behavior, `cargo tree` rendering, metadata exposure, and publish-time manifest normalization for namespaced features.

## Important APIs/data structures
- `project()` and `Package::new(...).publish()` create local and registry-backed fixtures with optional dependencies and feature tables.
- `Dependency` and `RegistryBuilder` support registry publication and verification of uploaded crate metadata.
- `publish::validate_upload_with_contents(...)` checks the exact normalized manifest and registry JSON emitted during publish.
- `p.cargo(...)` drives `check`, `run`, `tree`, `metadata`, and `publish`.
- `switch_to_resolver_2` is imported from `super::features2::switch_to_resolver_2` and reused in CLI syntax tests to ensure namespaced-feature diagnostics are stable across resolver versions.

## Control flow
The opening tests establish the parser and semantic baseline: valid use of `dep:baz` through a dependency's own feature, invalid references to nonexistent dependencies, rejection of `dep:` on non-optional dependencies, and backward-compatible implicit activation when an optional dependency is named directly in the features table.

The next group explores shadowing and implicit-feature suppression. `namespaced_shadowed_dep`, `namespaced_same_name`, `no_implicit_feature`, `crate_feature_with_explicit`, `optional_explicit_without_crate`, and `dep_feature_when_hidden` verify when an optional dependency does or does not create an implicit feature of the same name, and how explicit `dep:` entries change both activation and user-facing diagnostics.

Another major section is command visibility. `tree`, `tree_no_implicit`, `json_exposed`, and several CLI tests assert how namespaced features appear in `cargo tree -e features`, `cargo metadata --no-deps`, and `--features` parsing. These tests show that implicit `dep:` edges are represented in metadata, but hidden optional dependencies without an implicit feature are not directly activatable from the CLI.

The publishing tests (`publish_no_implicit` and `publish`) confirm that Cargo normalizes manifests correctly when uploading crates. Traditional implicit optional dependency features are flattened to plain feature names on publish, while explicit `dep:` entries are preserved in the package metadata and generated `Cargo.toml`.

The file ends with combined-syntax validation in `namespaced_feature_together` and feature-visibility checks in `dep_feature_when_hidden`, covering the confusing cases where `dep:` is mixed with `/` or where an optional dependency is intentionally hidden behind a differently named feature.

## Dependencies
- Internal harness: `crate::prelude::*`.
- `cargo_test_support::registry::{Dependency, Package, RegistryBuilder}`.
- `cargo_test_support::{project, publish, str}`.
- Cross-file dependency on `super::features2::switch_to_resolver_2`.

## Integration points
- Exercises Cargo manifest parsing for `[features]` entries containing `dep:name`, `dep:name/feature`, and standard `name/feature` forms.
- Integrates with `cargo metadata`, `cargo tree -e features`, and `cargo publish`, not just build/check flows.
- Validates serialization boundaries: manifest diagnostics, JSON metadata exposure, registry upload payloads, and normalized packaged manifests.
- Shares resolver-v2 helper logic with the resolver test suite, tying namespaced feature behavior to broader resolver-version handling.

## Risks
- This file encodes nuanced user-facing rules that are easy to regress when refactoring feature parsing or optional-dependency expansion.
- Several tests hinge on exact diagnostics that distinguish between implicit, explicit, hidden, and shadowed optional dependency cases; those messages carry important product semantics, not just formatting.
- Publish and metadata tests rely on exact serialized output, so changes in normalization policy or API shape will fail loudly.
- Because it imports a helper from another test module, local refactors in `features2.rs` can indirectly break this suite even if namespaced feature semantics are unchanged.

## Test/build signals
- Parser and CLI misuse cases fail with status `101` and precise manifest or feature-selection errors.
- Successful runtime/build cases use `run` or `check` output to show which features actually activated.
- `cargo tree -e features` output is used as the primary signal for visible feature edges and implicit-feature suppression.
- Publish tests validate both registry JSON and packaged `Cargo.toml`, giving strong evidence that namespaced features survive externalization correctly.
