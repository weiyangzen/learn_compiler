# Research: sources/cargo/src/cargo/diagnostics/rules/unused_workspace_package_fields.rs

## Purpose
This workspace lint flags keys in `[workspace.package]` that no member package inherits via `workspace = true`.

## Important APIs/Data Structures
- Static `LINT` metadata places the rule in `SUSPICIOUS`.
- `lint_workspace` gathers the key set from the raw `[workspace.package]` table and the inherited-key set from member package tables.
- `IndexSet` is again used for deterministic set-difference order.

## Control Flow
The rule reads the workspace package table directly from the parsed TOML document, not from a higher-level schema struct, then scans each member's `[package]` table for nested `{ workspace = true }` markers. Any workspace-package key not seen in that inherited set gets a report. When spans are present, the report highlights the key and offers a patch deleting the unused field.

## Dependencies
It depends on `Workspace`/`MaybePackage`, `IndexSet`, low-level TOML document access through `document()`, diagnostics span helpers, and cargo-util-terminal report types.

## Integration Points
The rule complements Cargo's inheritable field system represented in `workspace.rs` and manifest loading. It specifically targets author intent expressed in raw TOML structure rather than only normalized values.

## Risks
Because it inspects the raw TOML document directly, it is sensitive to schema/layout assumptions about how inherited fields are represented. As with the workspace dependency lint, missing document data suppresses precise diagnostics.

## Test/Build Signals
There are no local tests. Integration cases should include inherited and uninherited workspace package keys, plus manifests where the raw TOML structure does not map cleanly onto schema defaults.
