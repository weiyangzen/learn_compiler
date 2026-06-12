# Research: sources/coccinelle/popl09/pretty_print_popl.ml

## Purpose
Pretty-prints the richer POPL09 intermediate AST for debugging and inspection.

## Important APIs/Data Structures
Exports `pretty_print` and `pretty_print_e`. Internal helpers print terms, sequences, dots, and modification-coded end markers using `mcode` and `print_around`.

## Control Flow
The printer recursively emits existential binders, alternatives, dots forms, and atomic or `IfThen` terms. For mcode-wrapped tokens it decides whether to show minus markers, replacements, or before/after context based on the modification kind.

## Dependencies
Uses `Format`, `Ast_popl`, `Ast_cocci`, and `Pretty_print_cocci`.

## Integration Points
Supports debugging across the `popl09` translation and CTL-generation stages by showing the normalized intermediate tree.

## Risks
The output is intended for humans and bakes in older modification-display conventions. New constructors or mcode behaviors will require printer updates.

## Test/Build Signals
Compilation is the direct signal. Manual comparison of printed output against expected normalized forms is the practical behavioral check.
