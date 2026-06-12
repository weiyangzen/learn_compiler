# Research: sources/coccinelle/popl/asttopopl.ml

## Purpose
Translates `Ast_cocci` top-level code rules into the simplified `Ast_popl` sequence language used by the POPL prototype pipeline.

## Important APIs/Data Structures
Exports `top : Ast_cocci.top_level -> Ast_popl.sequence`. Internal workers `stm` and `stm_list` convert individual statements and statement lists into `Past.Term`, `Past.Or`, and `Past.DInfo` forms.

## Control Flow
`top` accepts only `Ast.CODE` nodes and delegates to `stm_list`. `stm` pattern matches restricted statement forms: atomic expressions/declarations, disjunctions, dots with one `WhenNot`, context-only nests, and loops where only the header matters. Unsupported cases print via `Pretty_print_cocci.statement` or immediately raise `failwith`.

## Dependencies
Uses `Ast_cocci`, `Ast_popl`, and `Pretty_print_cocci`.

## Integration Points
This is the entry translator used by `popl.ml` before before/after insertion and quantifier insertion. Its narrow accepted subset defines what kinds of SmPL rules the POPL path can process.

## Risks
Support is intentionally incomplete, with many constructs rejected as “complex” or “unsupported”. That makes the module easy to understand but fragile when exposed to general Coccinelle rule forms.

## Test/Build Signals
Successful translation of single-rule `Ast.CODE` inputs is the useful behavioral signal. Runtime failures on unsupported AST constructors are expected and are part of the current contract.
