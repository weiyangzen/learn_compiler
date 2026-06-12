# Research: sources/coccinelle/popl/asttopopl.mli

## Purpose
Declares the single entry point for lowering `Ast_cocci` top-level nodes into `Ast_popl`.

## Important APIs/Data Structures
Exports `val top : Ast_cocci.top_level -> Ast_popl.sequence`.

## Control Flow
No logic is present in the interface. It simply fixes the translator boundary for the rest of the POPL pipeline.

## Dependencies
Depends on `Ast_cocci` and `Ast_popl` types.

## Integration Points
Used by `popl.ml` and any external caller that wants the POPL-normalized representation without directly depending on implementation details.

## Risks
The minimal interface hides the translator’s strong subset restrictions, so callers only learn about unsupported constructs at runtime.

## Test/Build Signals
Compilation confirms the implementation provides the promised translator. Runtime validation comes from successful conversion of supported SmPL code rules.
