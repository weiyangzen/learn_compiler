# Research: sources/cargo/tests/testsuite/lints/non_kebab_case_features.rs

## Purpose
This file validates the `cargo::non_kebab_case_features` lint. It covers both explicit feature declarations and implicit feature names introduced by optional dependencies.

## Important APIs/Data Structures
- `project()` for local manifests.
- `Package::new(...).publish()` to create an optional dependency that implicitly defines a feature.
- Feature sources under test: `[features] foo_bar = []` and `[dependencies] foo_bar = { ..., optional = true }`.

## Control Flow
- `feature_name_explicit` verifies that an explicitly declared underscore feature emits a warning and suggests rewriting the feature key to kebab case.
- `feature_name_implicit` verifies that an optional dependency with an underscore name also triggers the lint, with diagnostics explaining the dependency-to-feature relationship rather than suggesting a direct feature-table edit.

## Dependencies
- `crate::prelude::*`, `cargo_test_support::{project, registry::Package, str}`.

## Integration Points
- Integrates Cargo's feature table parsing with the implicit feature-generation rule for optional dependencies.
- Uses registry resolution after lint emission, so the lint must coexist correctly with normal dependency fetching.

## Risks
- Implicit features are an easy place for diagnostics to become misleading because the source text is in `[dependencies]` but the conceptual problem is a generated feature name.
- This file only covers warning mode; severity changes are tested elsewhere in the suite.

## Test/Build Signals
- Both tests assert exact warning text and still proceed into registry locking/downloading, showing manifest acceptance at warn level.
