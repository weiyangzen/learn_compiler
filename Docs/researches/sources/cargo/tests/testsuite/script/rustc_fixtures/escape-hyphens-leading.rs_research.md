# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/escape-hyphens-leading.rs

## Purpose
This fixture verifies that longer dash fences can escape an interior line containing exactly `---`, allowing that sequence to appear inside frontmatter content safely.

## Important APIs/Data Structures
- Opening and closing fences use `----`.
- Multiline TOML string contains a raw `---` line.

## Control Flow
There is no meaningful runtime code beyond `main`. The manifest reader must match the four-dash fence length consistently and avoid prematurely closing on the internal three-dash line.

## Dependencies
- Checked by the generated tests in `script/rustc.rs`.
- Requires `#![feature(frontmatter)]`.

## Integration Points
- Locks in fence-length matching rules for Cargo’s embedded-manifest extraction.

## Risks
- Fence matching bugs can silently truncate frontmatter or misclassify body text as a close delimiter.

## Test/Build Signals
- Marked `//@ check-pass`.
- Success is recorded through the paired `.stdout` manifest snapshot.
