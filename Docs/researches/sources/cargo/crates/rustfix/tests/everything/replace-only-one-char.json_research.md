# Research: sources/cargo/crates/rustfix/tests/everything/replace-only-one-char.json

## Purpose
Recorded warning diagnostic for an unused variable with a simple underscore-prefix suggestion. It gives rustfix a minimal replacement case.

## Important APIs/Data Structures
The child help span targets the single-byte identifier `x` and suggests `_x` with applicability `MaybeIncorrect`. That one-span replacement is the central structure.

## Control Flow
The diagnostic consists of the warning, a note about lint defaults, and one actionable help message. Under `Filter::Everything`, rustfix should collect the suggestion.

## Dependencies
Consumed via the diagnostic parser and linked to `replace-only-one-char.rs`.

## Integration Points
Tests the interaction between permissive filtering and tiny replacements. It also shows that useful fixes can be marked as `MaybeIncorrect`, not only `MachineApplicable`.

## Risks
If callers use `MachineApplicableOnly`, this suggestion would be filtered out. The snapshot therefore illustrates a behavior that depends on explicit caller policy.

## Test/Build Signals
Serves as a JSON reference for the roundtrip test and documents the expected replacement extracted from the warning.
