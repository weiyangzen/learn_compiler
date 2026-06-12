# Research: sources/cargo/crates/rustfix/tests/edge_cases.rs

## Purpose
Implements a compact test harness for diagnostic fixtures that should parse successfully but yield no actionable suggestions. It protects `rustfix` from false positives on edge-case compiler output.

## Important APIs/Data Structures
Defines the `expect_empty_json_test!` macro, which expands into tests that read a JSON fixture, call `rustfix::get_suggestions_from_json`, and assert the returned vector is empty. It uses `HashSet::new()` and `Filter::Everything`.

## Control Flow
Each generated test loads a file from `tests/edge-cases`, parses it with `rustfix`, unwraps successful deserialization, and then checks `expected_suggestions.is_empty()`. The five macro invocations cover recorded failures and compiler diagnostics without fixes.

## Dependencies
Depends on standard `fs`, `std::collections::HashSet`, and the public `rustfix` API. It is entirely test-only.

## Integration Points
Bridges the static JSON fixtures with `get_suggestions_from_json`. Together they define a class of compiler outputs that must remain non-actionable even under the permissive `Everything` filter.

## Risks
The harness only checks emptiness, not specific parsed structure, so a schema regression that still happens to return zero suggestions could slip through. File paths are relative and must stay synchronized with the fixture layout.

## Test/Build Signals
All signals are explicit assertions in this file. It covers out-of-bounds spans, UTF-8 identifiers, missing `main`, empty files, and indented whitespace warnings.
