# Research: sources/cargo/src/cargo/diagnostics/rules/missing_lints_features.rs

## Purpose
This rule rejects use of unstable Cargo lint names or groups when the corresponding `cargo-features` gate is not enabled in the manifest.

## Important APIs/Data Structures
- `diagnose_manifest` scans workspace and package `[lints.cargo]` tables.
- `diagnose_manifest_inner` filters entries down to user-specified names that correspond to feature-gated lints/groups.
- `report_feature_not_enabled` builds the annotated error and help text.
- `find_lint_or_group` from `rules/mod.rs` provides default level and feature-gate lookup.

## Control Flow
The rule resolves both `workspace.lints.cargo` and `lints.cargo`, skipping the workspace path when the manifest is a real package to avoid duplicate handling. For each configured lint name it first resolves the real lint/group metadata, then uses `level_priority` to ensure the setting is actually user-specified. If the lint/group is behind a feature gate and `manifest.unstable_features()` does not include it, the rule emits a hard error with a TOML span and a help message suggesting `cargo-features = ["..."]`.

## Dependencies
It depends on Cargo schema lint tables, `Feature`, `ManifestFor`, span helpers from `report.rs`, and the lint registry in `rules/mod.rs`.

## Integration Points
This is registered as a plain `DiagnosticManifest` rule, so it runs even when cargo-lints are not enabled as an unstable CLI feature. It protects the contract that unstable lint names cannot be used silently.

## Risks
The rule cross-cuts parser config, feature gating, and lint lookup. A mismatch between the registry and gate checks would either block valid manifests or silently allow unstable lints without an opt-in. Because it only reports user-specified settings, changes in `level_priority` semantics would also change what it flags.

## Test/Build Signals
There are no local tests in the file. The strongest signals are diagnostics tests that enable or omit `cargo-features` and assert on the resulting hard errors.
