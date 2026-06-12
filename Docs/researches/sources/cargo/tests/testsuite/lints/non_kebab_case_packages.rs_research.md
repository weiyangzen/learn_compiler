# Research: sources/cargo/tests/testsuite/lints/non_kebab_case_packages.rs

## Purpose
This file tests the `cargo::non_kebab_case_packages` lint for package names that use underscores instead of kebab case.

## Important APIs/Data Structures
- `project()` for standard package manifests and script fixtures.
- Two name sources are covered: explicit `package.name = "foo_bar"` and script file stem `foo_bar` under `-Zscript`.

## Control Flow
- `package_name_explicit` checks the ordinary manifest case and expects a direct `package.name` rewrite suggestion.
- `package_name_from_script_name` checks synthesized package naming in script mode and shows that script execution can trigger both binary-name and package-name warnings from the same file stem.

## Dependencies
- `crate::prelude::*`, `cargo_test_support::project`, `cargo_test_support::str`.

## Integration Points
- Integrates package-name linting with unstable script-mode manifest synthesis.
- Demonstrates interaction with `non_kebab_case_bins`, which can fire alongside the package lint for script files.

## Risks
- Script mode combines multiple inferred identities from one file stem, so diagnostic ordering and grouping can change if inference code is rearranged.
- The file assumes Cargo's preferred package naming style is kebab case, which is a policy assertion rather than a parser constraint.

## Test/Build Signals
- Both cases are warning-level and assert exact stderr, including the extra edition-defaulting warning in script mode.
