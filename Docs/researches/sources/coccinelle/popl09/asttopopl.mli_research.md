# Research: sources/coccinelle/popl09/asttopopl.mli

## Purpose
Declares the lowering entry point from `Ast_cocci.top_level` into the `popl09` intermediate AST.

## Important APIs/Data Structures
Exports `val top : Ast_cocci.top_level -> Ast_popl.sequence`.

## Control Flow
No logic is present in the interface; it defines the single public translator boundary.

## Dependencies
Depends on `Ast_cocci` and `Ast_popl`.

## Integration Points
Used by `popl09/popl.ml` and available to any caller needing normalized POPL09 sequences.

## Risks
The interface hides the implementation’s subset restrictions and failure modes.

## Test/Build Signals
Compilation confirms the implementation exposes the expected translator.
