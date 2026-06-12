# Research: sources/cargo/src/cargo/diagnostics/rules/deferred_parse_diagnostics.rs

## Purpose
This rule surfaces manifest parser warnings that were deferred during TOML loading. It converts stored warning records into immediate shell output during the diagnostics pass.

## Important APIs/Data Structures
- `diagnose_manifest` is the only exported callback.
- It consumes `ManifestFor<'_>` so it can read warnings from either `Package` manifests or `VirtualManifest`s through `MaybePackage`.
- `DiagnosticStats` tracks whether each emitted warning is critical or non-critical.

## Control Flow
The function selects the warning source based on manifest scope. Package manifests use `pkg.manifest().warnings()`. Virtual workspace manifests use `vm.warnings()`. Real package manifests seen through the workspace path are skipped to avoid duplicate reporting. It then renders each warning against the relative manifest path, increments `error_count` for critical warnings and `warning_count` otherwise, and prints through `gctx.shell()`.

## Dependencies
It depends on `ManifestFor`, `MaybePackage`, `DiagnosticStats`, `GlobalContext`, and `rel_cwd_manifest_path`. The warning payloads come from earlier manifest parsing layers.

## Integration Points
`rules/mod.rs` registers this as a `DiagnosticManifest` pass, so it runs independently of cargo-lints feature gating. It is the bridge between parse-time warning accumulation and user-visible diagnostics.

## Risks
The main risk is double-reporting or dropped warnings when package/workspace branching changes. Because this rule only forwards stored warnings, any mismatch with manifest loading semantics can make parse diagnostics disappear or show up at the wrong scope.

## Test/Build Signals
No local tests are present. Confidence comes from end-to-end manifest parsing tests that expect parser warnings to be printed and counted correctly.
