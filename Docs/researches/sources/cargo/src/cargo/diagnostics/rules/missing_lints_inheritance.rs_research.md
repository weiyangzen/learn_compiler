# Research: sources/cargo/src/cargo/diagnostics/rules/missing_lints_inheritance.rs

## Purpose
This lint warns when a workspace defines `workspace.lints` but a member package has no local `[lints]` table, because Cargo does not implicitly inherit workspace lint settings.

## Important APIs/Data Structures
- Static `LINT` metadata classifies the rule as `SUSPICIOUS` and on-by-default once cargo lints are available.
- `lint_package` is the only runtime entry point.
- It inspects normalized TOML for workspace-level lints and package-level `lints` presence, then uses `Snippet`/`Patch` suggestions for fixes.

## Control Flow
The function first checks whether the workspace root has `workspace.lints`. If not, it exits. It then skips packages that already define a `lints` table. Otherwise it builds a primary report against the manifest path and adds up to two help suggestions: append `[lints]\nworkspace = true` to inherit the workspace settings, or append an empty `[lints]` table to make intentional non-inheritance explicit.

## Dependencies
It depends on `Workspace`, `Package`, `DiagnosticStats`, lint metadata types, `rel_cwd_manifest_path`, and cargo-util-terminal reporting primitives.

## Integration Points
`passes.rs` invokes it as a package lint. It complements the workspace-level lint configuration model from `workspace.rs` and the lint-level resolution logic in `lint.rs`.

## Risks
The rule relies on normalized TOML behavior and on a specific interpretation of "missing" configuration. If Cargo's inheritance semantics evolve, this could become noisy or misleading. The patch suggestions also append to EOF, so formatting/style conventions are delegated to later tooling.

## Test/Build Signals
No dedicated tests are present in the file. Behavioral confidence likely comes from manifest diagnostics tests that compare rendered fixes and ensure inheritance is not assumed implicitly.
