# Research: sources/coccinelle/popl09/insert_quantifiers.mli

## Purpose
Declares the quantifier insertion pass for `popl09` sequences.

## Important APIs/Data Structures
Exports `val insert_quantifiers : Ast_popl.sequence -> Ast_popl.sequence`.

## Control Flow
The interface is declarative only. It states that the pass rewrites a `popl09` sequence in place at the type level.

## Dependencies
Depends on `Ast_popl`.

## Integration Points
Used by `popl09/popl.ml` before formula generation.

## Risks
The simple type does not expose the richer scoping logic required for `IfThen` and `dots_bef_aft`.

## Test/Build Signals
Compilation and end-to-end formula tests are the relevant signals.
