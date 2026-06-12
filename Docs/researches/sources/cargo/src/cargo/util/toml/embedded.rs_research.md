# Research: sources/cargo/src/cargo/util/toml/embedded.rs

## Purpose
This module adapts Rust-script frontmatter into TOML text Cargo can parse as an embedded manifest and provides package-name sanitization for that workflow.

## Important APIs/Data Structures
- `expand_manifest(content) -> Result<String, FrontmatterError>` extracts or synthesizes TOML input from a script source.
- `sanitize_name(name) -> String` normalizes a package name using `PackageName::sanitize`.

## Control Flow
- `expand_manifest` first parses the source with `ScriptSource::parse`.
- If frontmatter exists, it accepts only an absent infostring or `cargo`; other infostrings produce targeted `FrontmatterError`s, with special messaging for `cargo,...` attributes.
- To preserve original line numbers during TOML parsing, it includes the source from file start through frontmatter end and inserts `#` before the opening fence so the frontmatter opener becomes a TOML comment.
- If there is no frontmatter, it returns the content after any shebang, treating the shebang region as implicit frontmatter for error-line-display purposes.
- `sanitize_name` chooses `_` or `-` as the placeholder depending on the input and delegates to schema-level sanitization.

## Dependencies
- Uses `cargo_util_schemas::manifest::PackageName` plus `ScriptSource` and `FrontmatterError` from `frontmatter.rs`.

## Integration Points
- Sits at the boundary between script-frontmatter parsing and TOML manifest parsing.
- Depends directly on the span-aware parsing behavior from `frontmatter.rs`.

## Risks
- Only the `cargo` infostring is accepted; any extensions are rejected.
- The inserted `#` comment hack is intentionally format-preserving but relies on TOML parser behavior.

## Test/Build Signals
This file includes local tests for the default empty expansion case and a frontmatter-based dependency manifest expansion case.
