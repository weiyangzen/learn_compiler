# Research: sources/cargo/tests/testsuite/package_features.rs

## Purpose
This file tests command-line feature selection semantics, especially in workspaces and package-targeted invocations. The coverage focuses on how `--features`, `--all-features`, and `--no-default-features` are interpreted for virtual workspaces, current packages, other workspace members, optional dependencies, non-members, and resolver v1 versus resolver v2 behavior.

## Important APIs/data structures
- `project()` from `cargo_test_support` is the main fixture builder. Each test creates a small workspace or package with features designed to fail loudly through `compile_error!` or runtime output.
- `Package::new(...).publish()` seeds the dummy registry so tests can distinguish workspace members from external packages and test optional dependency behavior.
- `Dependency` from `cargo_test_support::registry` is used in `non_member_feature` to publish a registry crate with an optional dependency graph.
- `p.cargo(...)` plus `.with_status(...)`, `.with_stderr_data(...)`, `.with_stdout_data(...)`, `.with_stderr_does_not_contain(...)`, and `.run()` form the assertion layer for CLI behavior.
- `switch_to_resolver_2(&p)` is the key cross-file integration point. It mutates a fixture to use resolver 2 so the same scenario can be checked under both old and new feature-resolution rules.
- `std::fmt::Write` is used by the local `make_toml` closure in `non_member_feature` to generate manifest variants for resolver and optional-dependency combinations.

## Control flow
The control flow is intentionally scenario-driven:
1. Build a small package or workspace whose source code reveals enabled features through `compile_error!` or printed markers.
2. Invoke Cargo with a specific feature-selection shape.
3. Assert either a success path with expected output or a failure path with an exact diagnostic and often a typo suggestion.

The major scenario groups are:
- Virtual-workspace root behavior: `virtual_no_default_features`, `virtual_features`, and `virtual_with_specific` verify that root-level feature flags are distributed across selected members and produce helpful errors when features are missing.
- Typo and suggestion quality: `virtual_typo_member_feature`, several branches in `virtual_no_default_features`, and `feature_default_resolver` check similar-name hints for both plain and `member/feature` syntax.
- Resolver-transition behavior: `other_member_from_current` and `feature_default_resolver` show the semantic difference between resolver 1 and resolver 2. In `other_member_from_current`, the same `run -p bar --features ...` commands are executed before and after `switch_to_resolver_2(&p)` to prove that feature interpretation changes materially.
- Optional dependency command-line UX: `command_line_optional_dep` through `command_line_optional_dep_many_paths` verify that dependencies referenced as `dep:bar` do not expose an implicit `bar` feature and that Cargo emits actionable guidance listing the features that would enable the dependency.
- Member-slash and non-member handling: `virtual_member_slash`, `non_member`, `non_member_typo`, `resolver1_member_features`, and `non_member_feature` explore the boundary between workspace members and external packages, including legacy allowances and explicit rejection in resolver 2.

One important structural detail is that several tests intentionally mutate the same fixture in place with `p.change_file("Cargo.toml", ...)` to walk through resolver v1/v2 and optional/non-optional permutations. That keeps the behavioral delta focused on manifest changes instead of filesystem changes.

## Dependencies
- `crate::prelude::*` for the Cargo test harness and command assertion DSL.
- `cargo_test_support::{basic_manifest, project, str}` for fixture generation and output matching.
- `cargo_test_support::registry::{Dependency, Package}` for registry-backed dependency scenarios.
- `super::features2::switch_to_resolver_2` for toggling resolver behavior during the tests.
- Standard-library formatting support from `std::fmt::Write`.

## Integration points
- Integrates with Cargo's workspace package selection rules by combining `-p` selectors with workspace roots and member-qualified feature names.
- Integrates with resolver-version behavior; this file is effectively a contract test for how the feature CLI changes between resolver 1 and resolver 2.
- Integrates with registry packages to validate the boundary between workspace-local feature selection and external dependency packages.
- Integrates with optional dependency modeling, especially the distinction between implicit features and `dep:`-only activation paths.

## Risks
- Many assertions depend on exact diagnostic wording and suggestion ordering. Improvements to error text could cause test churn even if semantics remain correct.
- Resolver-transition coverage is intentionally subtle. A change that alters when feature names are interpreted relative to `-p`, current directory, or workspace membership could break tests in ways that look inconsistent unless the resolver context is checked first.
- `non_member_feature` documents legacy allowances with `TODO` comments indicating some accepted behaviors may eventually become warnings or errors. That makes this file a likely hotspot during feature-selection tightening.
- Optional dependency help text truncation (`...` after several candidate features) is tested explicitly, so changes to suggestion ranking or formatting may need coordinated fixture updates.

## Test/build signals
- Success signals come from either a clean `check`/`run` finish or from printed feature markers like `f1`, `f2`, `f3`, and `f4` that prove the exact feature set seen by the compiled target.
- Failure signals are rich CLI diagnostics: missing-feature errors, "cannot specify features for packages outside of workspace", and help text for similarly named features or enabling paths for `dep:` optional dependencies.
- Several tests use `compile_error!` in source files to convert incorrect feature activation into deterministic compiler failures, which makes feature misresolution visible without needing runtime behavior.
- The file doubles as a regression suite for feature UX, not just for build correctness, because hint text and package-selection error boundaries are asserted directly.
