# Research: sources/cargo/crates/rustfix/tests/edge-cases/indented_whitespace.json

## Purpose
Captures a warning about non-ASCII whitespace in a multiline string continuation. It is used to prove that `rustfix` ignores diagnostics that describe a problem but offer no replacement text.

## Important APIs/Data Structures
The JSON has two spans, including a multi-line primary span and a labeled secondary span, but both carry `suggested_replacement: null`. The structure stresses span parsing more than suggestion extraction.

## Control Flow
Loaded by `edge_cases.rs`, parsed via `get_suggestions_from_json`, and expected to yield no suggestions. The diagnostic is informational-only from `rustfix`'s point of view.

## Dependencies
Consumed through the `diagnostics.rs` schema and the `edge_cases.rs` macro harness.

## Integration Points
Verifies that multi-line spans and indented JSON formatting do not confuse the parser, and that warnings without concrete edits remain non-actionable.

## Risks
If the compiler later emits a cleanup suggestion for this whitespace case, the expected empty output would become stale. The fixture also depends on correct Unicode handling inside the JSON text.

## Test/Build Signals
Referenced by the `indented_whitespace` test in `edge_cases.rs`. Passing means successful parse plus an empty suggestions list.
