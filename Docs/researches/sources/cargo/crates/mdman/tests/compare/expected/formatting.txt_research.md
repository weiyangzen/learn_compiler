# Research: sources/cargo/crates/mdman/tests/compare/expected/formatting.txt

## Purpose
Serves as the plain-text golden file for the `formatting` fixture, defining the expected output shape for headings, quotes, code blocks, lists, breaks, escaping, and special characters.

## Important APIs/data structures
- Snapshot data only; no executable APIs.
- Encodes expected text layout for the `TextFormatter`.

## Control flow
- Consumed by `tests/compare.rs` when `Format::Text` is selected for the `formatting` fixture.
- The file's sections visibly correspond to renderer features: nested headings, block quotes, code blocks, ordered/unordered lists, hard rules, and escaping behavior.

## Dependencies
- Depends conceptually on `mdman::convert` and `TextFormatter`, but has no code dependencies itself.

## Integration points
- Acts as the canonical regression oracle for plain-text rendering of complex markdown formatting.
- In particular, it verifies indentation widths, wrap points, and preservation of literal code block text.

## Risks
- Snapshot expectations are formatting-fragile; harmless wrapping changes will still fail tests.
- Some Unicode characters remain literal in text output, so terminal/font differences can make human review harder even though snapshot comparison is byte-based.

## Test/build signals
- Directly used by `compare.rs` through `snapbox`; any deviation in `.txt` formatting fails the test suite.
