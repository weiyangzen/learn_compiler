# Research: sources/cargo/tests/testsuite/lints/unused_workspace_package_fields.rs

## Purpose
This file validates the `cargo::unused_workspace_package_fields` lint for `[workspace.package]` inheritance. It checks that fields inherited by some members are not warned, while unused or unknown fields are diagnosed and still coexist with Cargo's generic unused-manifest-key warning.

## Important APIs and Data Structures
The test is built with `project()` and `str!` stderr snapshots. The important manifest data structure is the `[workspace.package]` table paired with member manifests that opt into inherited keys via `documentation.workspace = true` or `homepage.workspace = true`.

## Control Flow
The single test creates a workspace root and one member, enables the workspace-package lint, then runs `cargo fetch -Zcargo-lints` on nightly. The expected output shows two lint warnings for `rust-version` and `unknown`, followed by Cargo's ordinary `unused manifest key: workspace.package.unknown` warning for the package manifest.

## Dependencies
This file depends only on the testsuite prelude, `cargo_test_support::project`, and nightly `cargo-lints`. No custom helpers are defined.

## Integration Points
The case sits between workspace field inheritance and generic manifest validation. It demonstrates that Cargo's specialized workspace-package lint can reason about usage across members while the standard manifest-key validator still reports unknown keys independently.

## Risks
The suite will move if Cargo changes which workspace package fields are inheritable, how unknown keys are classified, or whether duplicate diagnostics are deduplicated. Because it asserts both specialized and generic warnings, any diagnostic unification work will hit this file.

## Test/Build Signals
Success is exact stderr containing two `unused field in workspace.package` warnings, a workspace warning summary, and one manifest-key warning for `workspace.package.unknown`. There is no compilation signal; the file is about manifest analysis during fetch.
