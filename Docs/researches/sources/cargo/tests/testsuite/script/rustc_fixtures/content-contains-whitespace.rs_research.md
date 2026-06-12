# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/content-contains-whitespace.rs

## Purpose
This fixture stresses frontmatter content handling with a broad set of Unicode and control whitespace characters. It checks that Cargo can pass such content through to TOML parsing, while documenting that TOML itself may reject it.

## Important APIs/Data Structures
- Shebang `#!/usr/bin/env -S cargo -Zscript`.
- `---cargo` fenced frontmatter with `package.description = """..."""`.
- Embedded whitespace characters spanning Unicode whitespace classes.

## Control Flow
The file contains no executable logic beyond `fn main() {}`. The test signal comes from Cargo reading the frontmatter block and attempting to interpret the TOML description literal.

## Dependencies
- Consumed through `script/rustc.rs` and its paired `.stderr` expectation.
- Requires `#![feature(frontmatter)]`.

## Integration Points
- Covers the boundary between rustc frontmatter lexing and Cargo TOML parsing.
- Demonstrates that lexical acceptance of whitespace and semantic TOML acceptance are distinct stages.

## Risks
- Easy to accidentally normalize or strip significant whitespace during editing.
- Tooling that rewrites line endings or Unicode content can invalidate the fixture.

## Test/Build Signals
- Marked `//@ check-pass` from rustc’s perspective, but Cargo-side expectation is failure via the paired stderr fixture.
- Comments explicitly warn maintainers not to edit whitespace casually.
