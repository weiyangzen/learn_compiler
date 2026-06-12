# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/frontmatter-crlf.rs

## Purpose
This fixture verifies that CRLF line endings are accepted in a script with frontmatter and shebang.

## Important APIs/Data Structures
- CRLF-terminated shebang and frontmatter lines.
- Dependency entry `clap = "4"`.
- `ignore-tidy-cr` comment preserving line endings.

## Control Flow
Cargo reads the file as a script, normalizes CRLF boundaries appropriately, and should extract the manifest block before the trivial `main`.

## Dependencies
- Executed by the `script/rustc.rs` harness.
- Uses nightly frontmatter feature.

## Integration Points
- Ensures Windows-style line endings do not break embedded manifest parsing.

## Risks
- Line-ending normalization bugs can shift fence detection or content slicing.

## Test/Build Signals
- `//@ check-pass`.
- Success is asserted through the paired stdout manifest snapshot.
