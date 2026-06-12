# Research: sources/cargo/crates/mdman/Cargo.toml

## Purpose
Defines `mdman`, an internal Cargo tool for converting markdown plus Handlebars templating into man pages, markdown, or wrapped plain text.

## Important APIs/data structures
- Package metadata: unpublished crate `mdman`, no versioned distribution intent.
- Dependencies: `anyhow`, `handlebars`, `pulldown-cmark`, `same-file`, `serde_json`, `url`.
- Dev dependency: `snapbox` for golden-output assertions.

## Control flow
- Manifest only; points at standard library/bin conventions under `src/lib.rs` and `src/main.rs`.
- Dependency mix shows a three-stage pipeline: template expansion, markdown parsing, format rendering.

## Dependencies
- Workspace-managed edition/license/lints.
- Runtime dependencies map directly to modules in the crate: templating, parser, URL handling, and error propagation.

## Integration points
- Used as an internal generator in the Cargo workspace, not intended for publication.
- `snapbox` signals snapshot-style regression tests for output stability.

## Risks
- No features or optional dependencies, so all formatter/parser behavior is always compiled in.
- Unpublished status lowers external compatibility pressure but can mask internal API drift.

## Test/build signals
- Presence of `snapbox` and compare tests indicates output stability is a primary build signal.
