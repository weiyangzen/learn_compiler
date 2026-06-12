# Research: sources/cargo/crates/rustfix/src/diagnostics.rs

## Purpose
Defines serde-deserializable Rust representations of rustc's JSON diagnostic schema. The module lets `rustfix` parse compiler output without linking against compiler internals.

## Important APIs/Data Structures
Key types are `Diagnostic`, `DiagnosticSpan`, `DiagnosticCode`, `DiagnosticSpanLine`, and `Applicability`. `Diagnostic` mirrors the root message, children, spans, and rendered text; `DiagnosticSpan` carries file/range/replacement metadata used later to build `Snippet` and `Replacement` values.

## Control Flow
The module is almost entirely declarative. Its control flow is serde-driven: JSON lines emitted by rustc are deserialized into these types, then consumed by higher-level collection logic in `lib.rs`.

## Dependencies
Depends only on `serde::Deserialize`. The documentation notes that the layouts are copied from `rustc_errors` JSON support.

## Integration Points
This module is the boundary between compiler JSON output and `rustfix`'s internal suggestion model. `collect_suggestions` in `lib.rs` relies on `suggested_replacement`, `suggestion_applicability`, child diagnostics, and span byte offsets defined here.

## Risks
Because the structs are copied rather than shared with rustc, schema drift in compiler output is a maintenance risk. Private fields like `level`, `label`, and `expansion` are preserved for deserialization compatibility even though `rustfix` does not fully interpret them.

## Test/Build Signals
The module points readers to JSON fixtures under `tests/`, and those fixtures exercise deserialization indirectly through `get_suggestions_from_json`. Successful parsing of real compiler output is the primary signal this schema still matches rustc well enough.
