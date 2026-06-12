# Research: sources/cargo/crates/rustfix/tests/everything/str-lit-type-mismatch.json

## Purpose
Recorded set of three `E0308` mismatched-type diagnostics for string and byte-string literals. It validates that rustfix can collect multiple suggestions from multiple diagnostics in one compiler output stream.

## Important APIs/Data Structures
Each diagnostic has a child help span suggesting either adding `b` or removing it. The file therefore contains three distinct actionable replacements over separate literal spans.

## Control Flow
`get_suggestions_from_json` should stream all objects in this file and accumulate three `Suggestion` values before `apply_suggestions` rewrites the source.

## Dependencies
Parsed by the `rustfix` diagnostic model and tied to `str-lit-type-mismatch.rs`.

## Integration Points
This fixture demonstrates accumulation across multiple top-level diagnostics, not just multiple solutions under one diagnostic.

## Risks
Compiler help wording for literal mismatches can change, and there are multiple opportunities for snapshot drift. Because the file is multi-diagnostic, partial parsing bugs could silently drop some fixes while still leaving others.

## Test/Build Signals
Used as a snapshot reference and as a conceptual basis for the multi-diagnostic application path in the roundtrip tests.
