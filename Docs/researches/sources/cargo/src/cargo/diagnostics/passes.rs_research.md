# Research: sources/cargo/src/cargo/diagnostics/passes.rs

## Purpose
`passes.rs` is the execution engine for Cargo's manifest parse diagnostics. It defines the rule callback shapes, categorizes rules by scope, and runs them over workspace and package manifests while respecting cargo-lints feature gating.

## Important APIs/Data Structures
- `ParsePassRule<'r>` is the dispatch enum with six variants: `DiagnosticManifest`, `LintManifest`, `DiagnosticWorkspace`, `LintWorkspace`, `DiagnosticPackage`, and `LintPackage`.
- Function type aliases (`FnDiagnosticManifest`, `FnLintWorkspace`, etc.) define the callback signatures each rule must satisfy.
- `emit_parse_diagnostics`, `emit_parse_ws_diagnostics`, and `emit_parse_pkg_diagnostics` orchestrate execution.

## Control Flow
`emit_parse_diagnostics` runs workspace-scoped rules first, remembers the first error, then iterates loaded packages and runs package-scoped rules on each real package. The workspace/package helpers each create a fresh `DiagnosticStats`, extract the relevant `[lints.cargo]` table, iterate all configured `ParsePassRule`s, and dispatch only the variants valid for that scope. Lint callbacks run only when `gctx.cli_unstable().cargo_lints` is enabled and the computed level is not `Allow`; plain diagnostics run regardless. Each helper ends with `stats.report_summary`, so warnings stay non-fatal and deny/forbid diagnostics abort the parse action after reporting.

## Dependencies
The file depends on `Workspace`, `Package`, `MaybePackage`, the manifest schema types for normalized lints tables, `DiagnosticStats`, `ManifestFor`, and `Lint` metadata. It relies on the shell-facing summary logic from `diagnostics/mod.rs`.

## Integration Points
`rules/mod.rs` builds the static `PARSE_PASS_RULES` table consumed here. Any new diagnostic rule becomes live only after being wrapped in the correct `ParsePassRule` variant. Commands that parse manifests and want lint output can call `emit_parse_diagnostics` against a constructed `Workspace`.

## Risks
Scope filtering is the main hazard. Sending a workspace rule to package manifests, or vice versa, would produce duplicate or misleading diagnostics. The file also relies on precise extraction of workspace-vs-package lint tables; changes there could make workspace lints appear ignored. Because it preserves only the first error while continuing to run later rules, control-flow changes can affect both output ordering and failure surfacing.

## Test/Build Signals
There are no direct tests in this file, but `rules/mod.rs` has structural tests that indirectly protect it by asserting the static parse-pass registry is sorted and synchronized with the lint list. End-to-end manifest parsing tests are the likely primary behavioral signal.
