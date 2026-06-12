# Research: sources/cargo/tests/testsuite/lints/mod.rs

## Purpose
This file is the umbrella entry point for Cargo manifest lint tests and also contains several top-level integration cases that do not belong to a narrower leaf module. It validates lint name normalization, workspace inheritance, lint capping across dependency boundaries, unstable-lint feature gating, Unicode diagnostic rendering, and explicit level overrides.

## Important APIs/Data Structures
- Module declarations (`blanket_hint_mostly_unused`, `error`, `implicit_minimum_version_req`, `inherited`, and others) define the lint suite composition.
- `project()` and `Package::new(...).publish()` build standalone and workspace manifests plus registry fixtures.
- `masquerade_as_nightly_cargo(...)` is central because many tests depend on `-Zcargo-lints` and dummy unstable lint features.
- Tested lint names include dummy lints such as `im_a_teapot` and `test_dummy_unstable`, plus real lints like `redundant_homepage`.

## Control Flow
- `dashes_dont_get_rewritten` verifies unknown-lint suggestions preserve user spelling and suggest the snake-case equivalent instead of rewriting automatically.
- `forbid_not_overridden` and `workspace_lints` show that higher-priority or forbidding lint levels in `[lints]` and `[workspace.lints]` block manifest parsing.
- `dont_always_inherit_workspace_lints` verifies members without `[lints]` receive the inheritance warning rather than implicitly inheriting workspace policy.
- `cap_lints` confirms dependency manifests do not leak their lint output into downstream dependents during resolution/fetch.
- `check_feature_gated`, `check_feature_gated_workspace`, and `check_feature_gated_workspace_not_inherited` enforce unstable-lint gating in package and workspace contexts.
- `unicode_report` snapshots the alternate Unicode diagnostic renderer, and `explicit_lint_level_overrides_default` proves per-lint configuration can escalate a default warning into an error.

## Dependencies
- `crate::prelude::*`.
- `cargo_test_support::{project, registry::Package, str}`.
- Leaf modules under the same directory provide the more specific lint suites.

## Integration Points
- Serves as the suite root for Cargo manifest lint behavior.
- Integrates lint parsing with workspace inheritance, priority ordering, unstable feature gates, dependency boundaries, and alternate diagnostic presentation.
- The module declarations are also part of the integration contract because removing or renaming a leaf file changes the executed suite.

## Risks
- This file mixes several orthogonal concerns, so regressions can be obscured if a future contributor treats it only as a module list.
- The dummy unstable lint path is intentionally synthetic; if the gating machinery changes, these tests fail even though end-user stable lints may still work.
- The `cap_lints` test is especially important because it encodes that dependency manifest lints should not surface when consumers fetch the dependency.

## Test/Build Signals
- Both warning and hard-error behaviors are covered, mostly through exact stderr snapshots and status `101`.
- Several tests stop at manifest parsing; others continue into registry update and locking output, showing the lint layer permits progress when configured as warnings.
