# Research: sources/cargo/crates/rustfix/tests/edge-cases/out_of_bounds.recorded.json

## Purpose
Records a real compiler failure for an unterminated string where spans extend across lines and no suggestion is available. It protects `rustfix` from trying to construct edits from malformed or non-fixable diagnostics.

## Important APIs/Data Structures
The file contains two newline-delimited diagnostic objects: the actual parse error and the follow-up abort message. The primary span crosses from one line into the next and still has no `suggested_replacement`.

## Control Flow
`edge_cases.rs` deserializes both JSON messages as a stream and expects `get_suggestions_from_json` to return an empty list. This validates that multiple diagnostics in one fixture are handled cleanly.

## Dependencies
Relies on serde streaming in `get_suggestions_from_json` and the `Diagnostic` schema in `diagnostics.rs`.

## Integration Points
This fixture is specifically about resilience to recorded compiler output that should never produce a rewrite. It covers the same parser path used for normal diagnostics but under more hostile input.

## Risks
Recorded diagnostics can lag behind current rustc output format. Because the file references a non-listed test source path, its value is mostly in shape and semantics rather than in compiling the named file today.

## Test/Build Signals
The `out_of_bounds_test` generated in `edge_cases.rs` is the direct signal. Success means stream parsing works and suggestion extraction stays empty.
