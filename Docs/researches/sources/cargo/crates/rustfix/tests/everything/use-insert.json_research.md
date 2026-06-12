# Research: sources/cargo/crates/rustfix/tests/everything/use-insert.json

## Purpose
Recorded unresolved-name diagnostic for a missing import. It validates that rustfix can handle a help suggestion that inserts text at the start of the file.

## Important APIs/Data Structures
The child help span has `byte_start == byte_end == 0` and suggests `use a::f;\n\n`. That zero-offset insertion payload is the important structure.

## Control Flow
The root error reports `cannot find function f in this scope`, while the child help carries the actual edit. The trailing abort and failure-note diagnostics should be ignored by suggestion collection.

## Dependencies
Parsed via `diagnostics.rs` and associated with the `use-insert.rs` source fixture.

## Integration Points
This fixture is a clean example of file-start insertion and of rustfix using child help messages to implement a semantic import repair.

## Risks
Import suggestions are compiler-version-sensitive, especially around paths and formatting. Any change in emitted blank lines or scope inference could break snapshot expectations.

## Test/Build Signals
Acts as a JSON snapshot for the roundtrip harness and documents the expected insertion-based fix.
