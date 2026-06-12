# Research: sources/coccinelle/popl/pretty_print_popl.ml

## Purpose
Pretty-prints the POPL intermediate AST for debugging and inspection.

## Important APIs/Data Structures
Exports `pretty_print` for full sequences and `pretty_print_e` for single elements. Internal printers `print_sequence`, `print_element`, and `print_dots` map each `Ast_popl` constructor to formatted output using `Format`.

## Control Flow
Printing recurses over sequence nodes, emitting existential binders, alternative groups, dots markers, and before/after annotations around `DInfo`. Raw rule elements are delegated to `Pretty_print_cocci.rule_elem`.

## Dependencies
Uses `Format`, `Ast_popl`, and `Pretty_print_cocci`.

## Integration Points
Useful during debugging of `asttopopl`, `insert_befaft`, `insert_quantifiers`, and `popltoctl` because it exposes the normalized intermediate representation.

## Risks
Formatting is diagnostic rather than machine-readable. If new AST constructors are added without printer updates, debugging support degrades quickly.

## Test/Build Signals
Compilation and manual inspection of printed forms are the main signals. No dedicated automated checks appear here.
