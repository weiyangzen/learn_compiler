# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/infostring-hyphen-leading.rs

## Purpose
This fixture rejects infostrings with a leading hyphen.

## Important APIs/Data Structures
- Opening line `--- -toml`.

## Control Flow
The parser recognizes the opening fence, then rejects the infostring token because it does not start as a valid identifier.

## Dependencies
- Covered by `script/rustc.rs`.

## Integration Points
- Another grammar boundary case for frontmatter labels.

## Risks
- Minimal; mainly protects syntax validation consistency.

## Test/Build Signals
- Expected invalid-infostring failure.
