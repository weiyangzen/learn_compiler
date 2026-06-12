# Research: sources/coccinelle/parsing_cocci/unparse_ast0.ml

## Purpose
`unparse_ast0.ml` pretty-prints `Ast0_cocci` trees for debugging, inspection, and parser output generation. It knows how to render modification kinds, positional metavariables, dots forms, rule structure, and the generic `anything` tagged union.

## Important APIs/data structures
- Exported printers: `expression_dots`, `parameter_list`, `statement_dots`, `ident`, `expression`, `typeC`, `parameterTypeDef`, `declaration`, `statement`, `top_level`, `unparse`, `unparse_anything`, and `unparse_x_to_string`.
- Global refs `quiet` and `full_ids` control rendering verbosity.
- `mcodekind` is the core formatter for minus/context/plus/mixed mcode decorations.
- Large mutually recursive printers cover essentially the entire AST0 surface.

## Control flow
- Printing usually starts with `unparse`, which emits `@@` separators and then prints each top-level element.
- Lower-level printers call `print_context` first so modification wrappers and position information are emitted consistently.
- Dots containers route through `dots`, while disjunctions route through `do_disj`.
- `unparse_anything` temporarily forces `quiet := true`, dispatches on the tagged fragment, prints the relevant substructure, then restores the prior flag state.
- `unparse_x_to_string` runs any printer inside `Common.format_to_string`.

## Dependencies
- Depends on `Format`, `Ast_cocci`, `Ast0_cocci`, and `Pretty_print_cocci`.
- Uses `Ast0toast.typeC` indirectly through `print_type`.
- Uses helpers from `Common` for optional printing and string capture.

## Integration points
- This module is a debugging and reporting utility for any phase that holds AST0 nodes.
- The tests `sources/coccinelle/parsing_cocci/tests/Makefile` likely consume output shaped by this printer through `../cocci_parser`.

## Risks
- The implementation is large, hand-written, and tightly coupled to AST0 constructors, which makes it fragile under AST evolution.
- Global mutable flags `quiet` and `full_ids` are convenient but non-reentrant.
- Some rendering paths include internal decoration characters for mixed/context code, so consumers expecting stable output need to control those flags carefully.

## Test/build signals
- The parser regression suite is the strongest indirect signal because its `.output` files are produced by parser-side printing.
- Compile-time coverage is broad because the file touches most AST0 constructors.
