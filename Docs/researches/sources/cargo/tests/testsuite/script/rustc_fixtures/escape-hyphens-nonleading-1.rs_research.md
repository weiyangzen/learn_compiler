# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/escape-hyphens-nonleading-1.rs

## Purpose
This fixture checks that `---` only needs escaping when it appears at the start of a line; indented or prefixed occurrences inside content should remain ordinary text.

## Important APIs/Data Structures
- Standard `---` fence.
- Description string containing lines beginning with a space before `---`.

## Control Flow
Cargo reads the frontmatter, preserving the multiline string. Because the dash sequences are not line-leading fence candidates, the parser should not terminate the block early.

## Dependencies
- Executed by the `script/rustc.rs` harness.

## Integration Points
- Encodes a precise fence-detection rule: line-leading position matters, not mere substring presence.

## Risks
- Whitespace handling regressions can turn a valid content line into a mistaken close delimiter.

## Test/Build Signals
- `//@ check-pass`.
- Success snapshot comes from the paired `.stdout` file.
