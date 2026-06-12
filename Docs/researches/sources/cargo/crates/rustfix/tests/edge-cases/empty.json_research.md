# Research: sources/cargo/crates/rustfix/tests/edge-cases/empty.json

## Purpose
Fixture containing a rustc `E0601` error for an entirely empty Rust source file. It exists to confirm that diagnostics with no concrete replacement suggestions do not produce actionable `rustfix` edits.

## Important APIs/Data Structures
The JSON includes a root `message`, `code`, one primary span with zero-length byte range, and a child note suggesting a `main` function without a `suggested_replacement`. That absence is the important structural detail for `rustfix`.

## Control Flow
`edge_cases.rs` loads this file, feeds it to `get_suggestions_from_json`, and asserts that the returned suggestion list is empty. No edits should be extracted because the note is informational rather than machine-applicable.

## Dependencies
Consumed by the `rustfix` test harness and interpreted through the serde structs in `diagnostics.rs`.

## Integration Points
Validates the boundary where rustc emits a helpful note but not a patch. It ensures `collect_suggestions` does not fabricate a replacement from a diagnostic that lacks `suggested_replacement` text.

## Risks
If rustc ever starts attaching an automatic fix for missing `main`, this fixture would stop matching current compiler behavior. The span uses line numbers starting at zero, which is unusual and therefore valuable as a parser edge case.

## Test/Build Signals
Directly referenced by the `empty` test generated in `edge_cases.rs`. The expected signal is an empty suggestions vector, not a parse failure.
