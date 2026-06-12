# Research: sources/cargo/crates/xtask-lint-docs/src/main.rs

## Purpose
Generates or verifies the `src/doc/src/reference/lints.md` documentation from Cargo's in-code lint metadata. It ensures the docs stay synchronized with the authoritative lint tables.

## Important APIs/Data Structures
Key functions are `cli`, `main`, `lint_groups`, `add_lint`, `add_level_section`, and `lint_docs_path`. Important inputs are `cargo::diagnostics::LINTS`, `LINT_GROUPS`, `Lint`, and `LintLevel`.

## Control Flow
`main` parses an optional `--check` flag, iterates all Cargo lints sorted by name, partitions them by default level, renders a markdown document containing group tables and per-lint sections, and either writes it to the canonical docs path or compares it against the existing file and errors if it is stale.

## Dependencies
Uses `cargo` for lint metadata, `clap` for the flag, `itertools` for sorting, and `anyhow` for error propagation. It also uses standard formatting and filesystem APIs.

## Integration Points
This tool is the bridge from Cargo's lint definitions in code to human-facing reference documentation. It knows the workspace-relative path to `lints.md` and embeds Cargo lint grouping semantics directly into generated markdown.

## Risks
Documentation output is deterministic but brittle to formatting changes; even small text shifts in lint docs or table formatting will cause `--check` failures. The path resolution assumes a stable workspace layout relative to `CARGO_MANIFEST_DIR`.

## Test/Build Signals
The strongest signal is `--check`, which fails if generated output differs from the committed docs file. Sorting and grouped sections make output stable enough for CI verification.
