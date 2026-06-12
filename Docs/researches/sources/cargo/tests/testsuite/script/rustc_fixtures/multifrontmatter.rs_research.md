# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/multifrontmatter.rs

## Purpose
This fixture ensures that only one frontmatter block is parsed at file start; a second block-like sequence later in the file should be treated as plain Rust tokens and fail accordingly.

## Important APIs/Data Structures
- An empty initial frontmatter block.
- A second `--- ... ---` sequence later in the file.

## Control Flow
The parser consumes the first frontmatter successfully, then returns to normal Rust parsing. When it encounters the second dash fence, it should no longer enter frontmatter mode and instead emit a standard parse error.

## Dependencies
- Checked via `script/rustc.rs` and its stderr snapshot.

## Integration Points
- Protects against recursive or repeated embedded-manifest parsing in a single file.

## Risks
- If repeated frontmatter were accepted accidentally, Cargo could slice source incorrectly or ignore user code.

## Test/Build Signals
- Failure expected with `expected item, found '-'`.
