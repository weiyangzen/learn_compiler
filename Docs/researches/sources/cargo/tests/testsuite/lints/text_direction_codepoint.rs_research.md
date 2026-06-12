# Research: sources/cargo/tests/testsuite/lints/text_direction_codepoint.rs

## Purpose
This file tests Cargo lints for bidirectional Unicode text-direction control characters in manifest comments and string literals. It is a security-oriented suite aimed at confusing source-text rendering.

## Important APIs/Data Structures
- `BIDI_MANIFEST`: shared manifest fragment containing `description`, `homepage`, and `repository` values plus comments with Unicode direction-control codepoints.
- `project()` creates standalone and workspace manifests around that fragment.
- Two lint knobs are exercised: `text_direction_codepoint_in_comment` and `text_direction_codepoint_in_literal`.

## Control Flow
- `bidi_comments_warn` enables only the comment lint and verifies three warnings, one for each affected comment.
- `bidi_literals_warn` enables only the literal lint and verifies warnings plus escape-based remediation hints for each literal.
- `bidi_real_workspace` places the bidi content in a real workspace root that also has a package, then expects both comment and literal warnings.
- `bidi_virtual_workspace` moves the bidi content into `[workspace.package]` metadata and verifies the same warnings occur for a virtual workspace whose member inherits those fields.

## Dependencies
- `crate::prelude::*`, `cargo_test_support::project`, `cargo_test_support::str`.

## Integration Points
- Integrates TOML parsing, source span reporting, workspace metadata inheritance, and Cargo's security lint infrastructure.
- The workspace cases show that Cargo linting inspects both direct package metadata and inherited workspace package metadata.

## Risks
- Unicode rendering is inherently fragile in snapshots. The file relies on replacement glyphs and precise `/u{...}` help text in diagnostics.
- Security diagnostics like these must balance visibility against false positives; a parser or renderer change could silently hide the specific codepoint markers users need to see.
- The virtual-workspace case is especially easy to miss in future refactors because there is no root package build target involved.

## Test/Build Signals
- The number and placement of warnings matter: three warnings for comment-only or literal-only, six warnings when both lints are enabled.
- Literal warnings must include the escape-based remediation hint; that hint is part of the contract.
