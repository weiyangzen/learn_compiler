# Research: sources/cargo/tests/testsuite/weak_dep_features.rs

## Purpose
This file validates Cargo's weak dependency feature syntax, primarily `dep?/feature`, across manifest parsing, CLI feature selection, resolver v1/v2 behavior, feature graph visualization, host/target decoupling, namespaced features, and publish-time normalization.

## Important APIs/Data Structures
- `require(enabled_features, disabled_features)` generates `compile_error!`-based source fixtures that make feature expectations executable.
- `Package`, `Dependency`, and `RegistryBuilder` build synthetic published crates with optional deps and feature relationships.
- `switch_to_resolver_2` mutates the test project to resolver v2 for A/B coverage.
- `cargo tree`, `cargo check`, `cargo run`, and `cargo publish` are all exercised because weak features affect multiple Cargo surfaces, not only resolution.

## Control Flow
- `simple` establishes the core behavior: `bar?/feat` should not activate an optional dependency on its own, but should apply the feature once the dependency is otherwise enabled.
- `deferred` tests deferred activation across a dependency chain where the optional edge becomes active later in resolution.
- `not_optional_dep` and `required_features` validate manifest-level rejection when `?` is used in invalid places.
- `optional_cli_syntax` compares command-line behavior under resolver v1 and v2, showing that resolver v2 avoids even downloading/building the optional dependency unless it is activated.
- `weak_with_host_decouple` is a key integration test proving resolver v2 can enable a weak feature in the build-dependency graph while leaving the normal dependency graph unactivated.
- `weak_namespaced`, `tree`, and `publish` extend coverage to namespaced `dep:` features, feature-graph presentation, and registry publication behavior.

## Dependencies
- Uses the Cargo testsuite prelude plus registry helpers from `cargo_test_support`.
- Pulls `switch_to_resolver_2` from the sibling `features2` tests, so this file depends on shared resolver test utilities.
- Exercises Cargo resolver, feature parser, tree output, and publish validation paths.

## Integration Points
- Ties manifest syntax to resolver internals and then to user-visible commands like `cargo tree` and `cargo publish`.
- Validates that weak features interact correctly with optional dependencies, namespaced features, and split host/target dependency graphs.
- Provides regression coverage for resolver v2 semantics, which are especially relevant for workspace and build-dependency correctness.

## Risks
- Weak features are semantically subtle; regressions can manifest as over-activation, under-activation, or misleading feature-graph output.
- Resolver v1 and v2 intentionally differ in some cases, so future changes must preserve the intended divergence rather than force accidental convergence.
- The tests rely on downloads/build counts and `cargo tree` formatting, which makes them sensitive to command-output changes.

## Test/Build Signals
- Primary signals are compile success/failure from generated `compile_error!` guards, plus exact stdout/stderr from `cargo tree`, `cargo check`, and `cargo publish`.
- The resolver-v2 transition is explicitly tested by cleaning the build directory and rerunning scenarios after `switch_to_resolver_2`.
- Host/target decoupling is verified by runtime assertions inside `main` and `build.rs`, not just by resolver output.
