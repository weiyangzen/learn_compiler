# Research: sources/cargo/crates/rustfix/tests/edge-cases/utf8_idents.recorded.json

## Purpose
Stores a recorded compiler error involving UTF-8 identifiers and tokenization. It checks that `rustfix` safely parses diagnostics with multibyte characters while still producing no edits when no replacements are supplied.

## Important APIs/Data Structures
Contains two JSON diagnostics: a syntax error with spans over Greek identifier text and a follow-up abort message. Byte offsets, column positions, and UTF-8 source snippets are the important data because they stress span parsing.

## Control Flow
The fixture is streamed through `get_suggestions_from_json` by `edge_cases.rs`, and the test asserts the result is empty. The parser must accept the Unicode-heavy JSON but avoid inventing changes.

## Dependencies
Consumed through `serde_json` streaming and the `DiagnosticSpan` model.

## Integration Points
Validates the Unicode boundary between compiler diagnostics and `rustfix`'s byte-range-based snippet model. It complements the replacement engine's own UTF-8 finalization error handling.

## Risks
UTF-8 fixtures are easy to damage with tooling or encoding mistakes. If rustc changes how it reports non-ASCII identifier errors, the fixture may stop reflecting real compiler output even if the parser still works.

## Test/Build Signals
Referenced by the `utf8_identifiers_test` in `edge_cases.rs`. Passing indicates both successful Unicode deserialization and zero extracted suggestions.
