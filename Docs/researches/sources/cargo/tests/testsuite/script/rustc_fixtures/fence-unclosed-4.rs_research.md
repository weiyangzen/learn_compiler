# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/fence-unclosed-4.rs

## Purpose
This fixture verifies that module-level inner doc comments can also provide a recovery boundary after an unclosed frontmatter opener.

## Important APIs/Data Structures
- Opening `----cargo`.
- Inner doc comment `//! ...`.

## Control Flow
The parser reports the unclosed frontmatter and should recover once it reaches module-content syntax, allowing the remainder of the file to parse.

## Dependencies
- Checked by `script/rustc.rs`.

## Integration Points
- Broadens recovery coverage beyond feature attributes to documentation forms common in real crates.

## Risks
- Recovery differences around doc comments can change whether later code is parsed at all.

## Test/Build Signals
- Paired stderr fixture validates the chosen recovery path.
