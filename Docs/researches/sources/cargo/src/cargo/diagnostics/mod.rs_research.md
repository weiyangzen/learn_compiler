# Research: sources/cargo/src/cargo/diagnostics/mod.rs

## Purpose
`diagnostics/mod.rs` is the façade for Cargo's manifest diagnostics subsystem. It re-exports lint metadata and TOML-span helpers, defines shared warning/error accounting, and provides `ManifestFor` so rules can run uniformly against package manifests or workspace manifests.

## Important APIs/Data Structures
- `DiagnosticStats` tracks `warning_count` and `error_count`, exposes `record_warning`, `record_error`, `record_lint`, and `report_summary`.
- `ManifestFor<'a>` distinguishes `Package(&Package)` from `Workspace { ws, maybe_pkg }`.
- Re-exports from sibling modules provide the public surface used by rules and passes: `Lint`, `LintGroup`, `LintLevel`, `LintLevelProduct`, `LintLevelSource`, `get_key_value`, `get_key_value_span`, and `rel_cwd_manifest_path`.

## Control Flow
Rules and passes create a `DiagnosticStats`, record lint outcomes through `record_lint`, and then call `report_summary`. Summary reporting warns if any warnings were emitted and converts nonzero errors into a fatal `bail!` mentioning the parse action and manifest/workspace name. `ManifestFor` centralizes context lookups such as rust version, edition, raw contents, parsed TOML document, and unstable feature set, so rule code does not need to duplicate package/workspace branching.

## Dependencies
The module depends on Cargo core types (`Workspace`, `Package`, `MaybePackage`, `Edition`, `Features`), Cargo schema types (`RustVersion`, `TomlToolLints`), and `GlobalContext` for shell output. It also delegates to the sibling `lint`, `report`, `passes`, and `rules` modules.

## Integration Points
`passes.rs` uses `ManifestFor` and `DiagnosticStats` as the shared execution contract for all parse-pass rules. Individual rules use `ManifestFor::lint_level` to combine manifest lint config with lint metadata. CLI-facing commands ultimately observe summary failures through `report_summary`.

## Risks
This module is small but policy-heavy. `record_lint` encodes the warn-vs-error mapping for all lint levels, so changing it would globally alter failure behavior. `ManifestFor::Workspace` uses workspace-level rust-version and unstable-feature information, which means subtle changes here can shift MSRV or feature-gate behavior across every workspace lint.

## Test/Build Signals
There are no local tests in this file. Confidence comes from the typed contract with `passes.rs` and from downstream lint tests that would fail if `DiagnosticStats` or `ManifestFor` stopped classifying contexts correctly.
