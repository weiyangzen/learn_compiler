# Research: sources/coccinelle/parsing_cocci/strip_ast.mli

## Purpose
`strip_ast.mli` defines the public stripping surface for removing modification and line metadata from many `Ast_cocci` categories.

## Important APIs/data structures
- Exposes a family of `strip_*` functions for identifiers, expressions, types, declarations, statements, dots containers, top-level nodes, macro-definition pieces, and the generic `anything` sum type.
- The breadth of the API shows the module is intended as shared infrastructure rather than a one-off helper.

## Control flow
- The interface suggests each exported function is a pure transformer returning the same AST category with metadata stripped.
- No stateful or incremental API is exposed.

## Dependencies
- Depends on a wide portion of the `Ast_cocci` type graph, including wrappers for dots and `anything`.

## Integration points
- Can be called by any later module needing normalized structural comparison across specific AST categories.
- The presence of `strip_top_level` and `strip_anything` makes it suitable for generic utilities and debugging tools.

## Risks
- The broad interface couples the module tightly to AST evolution; adding new categories elsewhere may require parallel additions here.

## Test/build signals
- Build failures will surface if `Ast_cocci` type definitions change.
- Correctness is mostly validated indirectly through code paths that depend on stripped comparison.
