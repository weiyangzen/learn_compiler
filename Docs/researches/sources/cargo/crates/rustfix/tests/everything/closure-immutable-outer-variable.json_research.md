# Research: sources/cargo/crates/rustfix/tests/everything/closure-immutable-outer-variable.json

## Purpose
Recorded diagnostic for mutability of a captured outer variable. It verifies that rustfix can extract a machine-applicable insertion from a child help diagnostic.

## Important APIs/Data Structures
The root error is `E0594`, and the child help span has `suggested_replacement: "mut "` at a zero-length range in the `let y = true;` line. That insertion-only replacement is the central datum.

## Control Flow
When used for snapshot comparison, this file shows the shape rustfix is expected to understand: a root assignment error, one child help containing the edit, and trailing abort/failure-note diagnostics that should be ignored.

## Dependencies
Parsed through `rustfix`'s JSON diagnostic schema and associated with the corresponding `.rs` fixture.

## Integration Points
Supports the insertion-only path in the replacement engine and demonstrates extraction from a child diagnostic rather than the primary span.

## Risks
The fixture uses escaped `/n` sequences in rendered text rather than literal newlines, reflecting exact recorded output rather than pretty formatting. That fidelity is useful for regression coverage but can be harder to read and maintain.

## Test/Build Signals
Acts as a diagnostic snapshot reference for the roundtrip test harness, especially when compiler output changes.
