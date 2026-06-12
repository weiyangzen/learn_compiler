# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/fence-unclosed-6.rs

## Purpose
This fixture validates location tracking when multiple possible recovery candidates exist after an unclosed frontmatter opener.

## Important APIs/Data Structures
- Opening `---`.
- Subsequent lines with emoji-prefixed and indented dash sequences.
- Comment references issue `#146847`.

## Control Flow
The parser should report the unclosed frontmatter at the correct recovered location instead of attributing the error to one of the later misleading dash runs.

## Dependencies
- Run through `script/rustc.rs` with stderr expectations.

## Integration Points
- Guards diagnostic span accuracy, which directly affects Cargo’s embedded-manifest error usability.

## Risks
- Span tracking regressions are easy to introduce when adjusting recovery heuristics.

## Test/Build Signals
- Failure fixture focused on error location quality rather than semantic manifest content.
