# Research: sources/coccinelle/popl/insert_quantifiers.mli

## Purpose
Declares the quantifier-insertion normalization pass for the POPL intermediate representation.

## Important APIs/Data Structures
Exports `val insert_quantifiers : Ast_popl.sequence -> Ast_popl.sequence`.

## Control Flow
No logic is in the interface. It documents that the pass keeps the same top-level representation while enriching it with explicit existential nodes.

## Dependencies
Depends on `Ast_popl`.

## Integration Points
Used by `popl.ml` immediately before CTL conversion.

## Risks
The minimal type does not expose the pass’s reliance on free-variable analysis or its assumption that quantifiers have not been inserted already.

## Test/Build Signals
Compilation is the direct signal. Semantic validation happens through downstream matching behavior.
