# Research: sources/cargo/crates/rustfix/tests/everything/str-lit-type-mismatch.fixed.rs

## Purpose
Expected fixed output for several string-literal type mismatches. It demonstrates multiple independent literal rewrites in one file, including adding and removing a leading `b`.

## Important APIs/Data Structures
The important lines are `b"foo"`, `b"baaa"`, and `"foo"` in the final typed bindings. Together they show both directions of byte-string conversion.

## Control Flow
The file is a compile target and snapshot, not a runtime-focused program.

## Dependencies
Paired with the unfixed source and recorded diagnostics.

## Integration Points
Shows that rustfix can apply several suggestions from the same source file in one pass, each targeting a different span.

## Risks
Literal fixes rely on exact byte ranges and token forms. If any replacement offset is wrong, the file would still parse but have the wrong type or syntax.

## Test/Build Signals
`parse_and_replace.rs` compares transformed source against this file and recompiles it to ensure all three fixes produce valid code.
