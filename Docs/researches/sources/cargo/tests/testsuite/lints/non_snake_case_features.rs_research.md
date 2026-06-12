# Research: sources/cargo/tests/testsuite/lints/non_snake_case_features.rs

## Purpose
This file validates the `cargo::non_snake_case_features` lint for feature names that use hyphens rather than snake case.

## Important APIs/Data Structures
- `project()` creates local manifests with either explicit features or optional dependencies.
- `Package::new(...).publish()` supplies a hyphenated optional dependency for the implicit-feature case.
- Feature sources under test: `[features] foo-bar = []` and `[dependencies] foo-bar = { ..., optional = true }`.

## Control Flow
- `feature_name_explicit` expects a warning and a direct rewrite from `foo-bar` to `foo_bar`.
- `feature_name_implicit` expects a warning at the dependency line and explains that the optional dependency causes the implicit feature name.

## Dependencies
- `crate::prelude::*`, `cargo_test_support::{project, registry::Package, str}`.

## Integration Points
- Mirrors the kebab-case feature suite but in the opposite naming-policy direction.
- Confirms the lint engine can reason about implicit features generated from dependency keys.

## Risks
- The pair of feature-naming lints (`non_kebab_case_features` and `non_snake_case_features`) can look contradictory unless the surrounding policy is understood. This file depends on explicit per-lint opt-in to make the intended naming convention unambiguous.
- As with the kebab-case variant, implicit-feature diagnostics can regress if Cargo changes how optional dependencies are surfaced.

## Test/Build Signals
- Warnings are asserted exactly, and registry resolution still completes afterward.
