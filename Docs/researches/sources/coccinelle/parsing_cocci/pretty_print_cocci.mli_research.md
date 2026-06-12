# Research: sources/coccinelle/parsing_cocci/pretty_print_cocci.mli

## Purpose
`pretty_print_cocci.mli` exposes the public pretty-printing API for semantic Coccinelle ASTs and fragments.

## Important APIs/data structures
- High-level emitters:
  `unparse`, `unparse_to_string`.
- Fragment printers:
  `expression`, `expression_to_string`, `ident`, `declaration`, `statement`, `statement_dots`, `rule_elem`, `rule_elem_to_string`.
- Token/operator/type printers:
  `print_mcodekind`, `constant`, `assignOp`, `simpleAssignOp`, `opAssignOp`, `fixOp`, `unaryOp2c`, `unaryOp`, `binaryOp`, `arithOp`, `logicalOp`, `const_vol`, `sign`, `structUnion`, `storage`, `baseType`, `fullType`, `typeC`, `inc_file`.
- Generic dispatch/output controls:
  `print_around`, `print_anything`, `pp_print_anything`, `print_plus_flag`, `print_minus_flag`, `print_rule_elem`, `print_when_modif`, `dependency`.

## Control flow
- The interface shows a layered design:
  low-level token/operator printers,
  mid-level AST node printers,
  top-level rule serialization APIs.
- Separate `*_to_string` functions indicate both direct stream printing and string materialization are supported.

## Dependencies
- Public types depend on `Ast_cocci` categories and `Ast_cocci.befaft`.

## Integration points
- The module can be used by parser diagnostics, debugging tools, or exporters needing textual `.cocci` output from semantic AST nodes.

## Risks
- The API is intentionally concrete; any AST evolution requires synchronizing this printing surface or consumers will lose coverage.
- Mutable flags in the public interface expose printer-global state to callers, which can produce nonlocal output changes.

## Test/build signals
- OCaml typechecking ensures printer/category compatibility.
- Golden tests on `*_to_string` outputs are the natural validation mechanism for this interface.
