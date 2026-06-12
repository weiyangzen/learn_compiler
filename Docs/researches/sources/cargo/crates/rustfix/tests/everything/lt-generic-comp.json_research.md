# Research: sources/cargo/crates/rustfix/tests/everything/lt-generic-comp.json

## Purpose
Recorded diagnostic for a parser ambiguity where `<` is read as generic arguments rather than a comparison. It verifies that rustfix can apply a whole-span replacement suggested by rustc.

## Important APIs/Data Structures
The root error has two spans describing the ambiguity, and the child help replaces `x as u32` with `(x as u32)`. That single replacement text is the actionable payload.

## Control Flow
This fixture captures the compiler-help pattern for expression parenthesization. In the test flow, it serves as a diagnostic snapshot and reference for expected extraction behavior.

## Dependencies
Consumed via `get_suggestions_from_json` and tied to the `lt-generic-comp.rs` source.

## Integration Points
Shows that suggestions do not always target the exact token marked as primary in the root error; instead, a child help can replace a broader preceding span.

## Risks
Parser diagnostics are sensitive to edition and parser improvements. If rustc starts emitting a different span or replacement string, the fixture may drift from live output.

## Test/Build Signals
Functions as the expected JSON shape when the roundtrip harness needs to compare actual compiler diagnostics against recorded ones.
