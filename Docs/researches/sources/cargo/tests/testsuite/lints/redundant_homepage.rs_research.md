# Research: sources/cargo/tests/testsuite/lints/redundant_homepage.rs

## Purpose
This file tests the `cargo::redundant_homepage` lint, which flags `package.homepage` when it duplicates either `repository` or `documentation`.

## Important APIs/Data Structures
- `project()` constructs three manifests:
- Direct redundancy with `repository`.
- Direct redundancy with `documentation`.
- Workspace-inherited redundancy using `[workspace.package]` plus `*.workspace = true`.
- Each case sets `[lints.cargo] redundant_homepage = "warn"` to make the signal explicit.

## Control Flow
- `with_repo` checks duplication against `repository`.
- `with_docs` checks duplication against `documentation`.
- `inherited` verifies the same rule works when the redundant values are inherited from workspace package metadata rather than written inline.

## Dependencies
- `crate::prelude::*`, `cargo_test_support::project`, `cargo_test_support::str`.

## Integration Points
- Integrates package metadata normalization, workspace-package inheritance, and manifest lint diagnostics.
- The inherited case shows that the lint reasons over effective values, not only literal package-table text.

## Risks
- Equality and normalization semantics matter here. If URL normalization changes, the lint may become too strict or too weak.
- The inherited case depends on accurate span selection for `homepage.workspace = true`, which is less direct than a normal string literal span.

## Test/Build Signals
- All three cases are warning-level and assert exact diagnostics, including the fix suggestion to remove `package.homepage`.
