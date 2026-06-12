# Research: sources/cargo/tests/testsuite/lints/non_snake_case_packages.rs

## Purpose
This file tests the `cargo::non_snake_case_packages` lint for hyphenated package names when a workspace chooses snake case as its naming policy.

## Important APIs/Data Structures
- `project()` constructs a normal manifest case and a `-Zscript` case.
- Name sources are explicit `package.name = "foo-bar"` and synthesized package name from a script file stem `foo-bar`.

## Control Flow
- `package_name_explicit` expects a warning with a direct `foo-bar` to `foo_bar` fix suggestion.
- `package_name_from_script_name` checks script mode and verifies the fix suggestion is expressed in terms of renaming the file stem used to infer the package name.

## Dependencies
- `crate::prelude::*`, `cargo_test_support::project`, `cargo_test_support::str`.

## Integration Points
- Integrates naming-policy linting with script-mode package inference.
- Complements the kebab-case package suite by proving Cargo can enforce alternate style policies when explicitly configured.

## Risks
- This file shares the same instability risk as other script-mode tests.
- The lint policy is contextual; contributors unfamiliar with the surrounding suite may misread it as contradicting Cargo's more common kebab-case guidance.

## Test/Build Signals
- Both tests are warning-only and rely on exact stderr snapshots, including script-mode edition warnings where applicable.
