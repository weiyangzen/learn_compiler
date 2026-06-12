# Research: sources/coccinelle/popl/insert_befaft.mli

## Purpose
Declares the before/after annotation pass over POPL sequences.

## Important APIs/Data Structures
Exports `val insert_befaft : Ast_popl.sequence -> Ast_popl.sequence`.

## Control Flow
The interface contains no executable flow. It establishes that the pass preserves the outer `Ast_popl.sequence` type while enriching internal `DInfo` payloads.

## Dependencies
Depends on `Ast_popl`.

## Integration Points
Consumed by `popl.ml` and available to any caller that wants explicit dots boundary information before CTL translation.

## Risks
The signature alone does not communicate the precondition that quantified nodes should not already be present.

## Test/Build Signals
Compilation ensures the implementation matches the pass boundary. Behavioral validation comes from downstream CTL generation on dots-heavy rules.
