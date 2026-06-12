# Research: sources/cargo/src/cargo/diagnostics/rules/text_direction_codepoint_in_comment.rs

## Purpose
This correctness lint detects bidirectional Unicode control codepoints inside manifest comments, guarding against visually misleading source similar to Trojan Source style attacks.

## Important APIs/Data Structures
- Static `LINT` metadata defaults this rule to `Deny` through the `CORRECTNESS` group.
- `UNICODE_BIDI_CODEPOINTS` lists the disallowed control characters.
- `BiDiEvent` records one parsed comment token plus the bidi spans it contains.
- `BiDiCollector` implements `toml_parser::parser::EventReceiver` and captures only comment events.

## Control Flow
`lint_manifest` skips the workspace wrapper path for real packages, then scans raw manifest contents for any bidi codepoint bytes. If none are present it exits early. Otherwise it tokenizes the source with `toml_parser`, collects comment events that overlap those byte ranges, and emits one report per affected comment. Each report marks the whole comment as context and the specific control characters as primary spans, with the first report also carrying the lint source note.

## Dependencies
It depends on `toml_parser` for tokenization and event spans, cargo-util-terminal reporting types for snippets/annotations, and diagnostics helpers for manifest-path rendering.

## Integration Points
The rule is registered as a manifest lint and runs before package/workspace-specific rules. It complements the literal-oriented sibling rule by covering comments, which would otherwise not appear in typed TOML data.

## Risks
The implementation mixes raw byte scanning with parser token spans. If parser behavior changes or comments are tokenized differently, span grouping could drift. Because the rule denies by default, false positives would become hard failures for manifest parsing.

## Test/Build Signals
No unit tests are present locally. The algorithm's safety depends on end-to-end diagnostic tests that feed manifests containing bidi controls in comments and verify exact highlighting.
