# Research: sources/coccinelle/parsing_c/sexp_ast_c.mli

## Purpose
`sexp_ast_c.mli` exposes string serialization hooks for `Ast_c` nodes in an s-expression-like form, mainly for debugging and inspection.

## Important APIs/data structures
- `string_of_expression : Ast_c.expression -> string`
- `string_of_program : Ast_c.program -> string`
- `show_info : bool ref`
- `show_qualifier : bool ref`
- `show_expr_info : bool ref`

## Control flow
- The interface itself has no execution logic.
- The exported mutable flags show that the implementation supports configurable serialization detail, likely toggling token info, qualifiers, and expression annotations during traversal.

## Dependencies
- `Ast_c.expression`
- `Ast_c.program`

## Integration points
- Commented-out code in `test_parsing_c.ml` references this module for parse-and-print debugging.
- The mutable flags let external tooling tune output verbosity without altering serialized data structures directly.

## Risks
- The use of global `bool ref` flags implies process-wide mutable behavior; concurrent or nested callers could interfere with each other.
- Only the interface is in scope here, so output stability and exact format contracts are not visible from this file alone.

## Test/build signals
- `test_parsing_c.ml` contains a disabled `parse_and_print_sexp` helper, indicating intended manual/debug usage rather than an active test path.
- Build-time signature checking ensures the implementation exports the two renderers and three flags.
