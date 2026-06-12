# Research: sources/cargo/crates/rustfix/tests/edge-cases/no_main.json

## Purpose
Provides another `E0601` missing-main diagnostic, this time for a non-empty file. It ensures that a compiler label suggesting a `main` function still does not count as an automatic fix.

## Important APIs/Data Structures
Contains a single span pointing at the end of the line in `no_main.rs` and a label string, but no `children` with `suggested_replacement`. The presence of a label without a replacement is the key distinction.

## Control Flow
The fixture is read by `edge_cases.rs`, deserialized, and expected to produce zero suggestions. It specifically tests the path where the root span itself carries human guidance.

## Dependencies
Bound to `no_main.rs` by filename and consumed through the `rustfix` diagnostic parser.

## Integration Points
Helps define `rustfix`'s extraction rules: labels and error messages alone are not edits. This guards against over-eager transformation of non-fixable diagnostics.

## Risks
Compiler output shape changes around `E0601` could make this fixture obsolete. The explicit byte/column placement at end-of-line is also an edge case worth preserving.

## Test/Build Signals
Used by the `no_main` test in `edge_cases.rs`; success means the parser accepts the JSON and emits no suggestions.
