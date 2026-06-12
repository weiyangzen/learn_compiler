# Research: sources/cargo/crates/rustfix/tests/everything/handle-insert-only.json

## Purpose
Recorded syntax-error diagnostic for a missing comma in a `match` arm. It specifically tests handling of an insertion-only compiler help with `suggestion_applicability: "Unspecified"`.

## Important APIs/Data Structures
The root error points at `=>` on the second arm, while the child help span inserts `","` at a zero-length byte range on the previous line. That split between error site and fix site is the notable structure.

## Control Flow
Serves as a snapshot of the diagnostic shape rustfix must interpret: child help spans provide the actual replacement, not the primary span.

## Dependencies
Parsed by `rustfix` through `diagnostics.rs` and associated with the `handle-insert-only.rs` source fixture.

## Integration Points
Supports tests around zero-length replacement ranges and around using `Filter::Everything` to include fixes whose applicability is not machine-applicable.

## Risks
Because applicability is `Unspecified`, behavior depends on callers selecting the permissive filter. Any shift in compiler suggestion formatting or applicability classification could affect whether this case is exercised the same way.

## Test/Build Signals
Used in snapshot comparison flows and conceptually backs the insertion-only path verified by the fixed source.
