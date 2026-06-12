# Research: sources/coccinelle/parsing_cocci/unparse_ast0.mli

## Purpose
`unparse_ast0.mli` defines the public pretty-printing/debugging surface for `Ast0_cocci` nodes and fragments.

## Important APIs/data structures
- Exposes printers for key AST0 categories: dots lists, identifiers, expressions, types, parameters, declarations, statements, top-level nodes, whole rules, and generic `anything`.
- `val statement : string -> Ast0_cocci.statement -> unit` stands out because indentation/prefix control is explicit for statements.
- `val unparse_x_to_string : ('a -> unit) -> 'a -> string` provides a generic capture utility for any of the printers.

## Control flow
- The interface supports both direct printing to the current formatter and capture-to-string workflows.
- Whole-rule printing and fragment printing are separated.

## Dependencies
- Depends on many `Ast0_cocci` categories.

## Integration points
- Used by parser tooling, debugging code, and likely regression-output generation.

## Risks
- Output stability matters for tests; interface consumers may couple to exact text formatting even though the API does not promise a stable textual contract.

## Test/build signals
- Signature drift is caught at compile time.
- End-to-end parser output tests provide the practical runtime signal.
