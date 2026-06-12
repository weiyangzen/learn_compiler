# Research: sources/coccinelle/python/pycocci_aux.ml

## Purpose
Provides helper functions for converting OCaml AST/metavariable bindings into printable string forms suitable for Python exposure.

## Important APIs/Data Structures
Key helpers are `caller`, `callernl`, `exprlistrep`, `paramlistrep`, `initlistrep`, `fieldlistrep`, and `stringrep`. These functions return either pretty-printed strings or `(summary, elements)` pairs for list-valued metavariables.

## Control Flow
The generic `caller` helpers collect pretty-printer callbacks into a string list, then concatenate the result. Specialized wrappers invoke `Pretty_print_c` printers for expressions, argument lists, parameter lists, initializer lists, fields, and the many variants of `Ast_c.metavar_binding_kind`.

## Dependencies
Opens `Ast_c` and `Common`, and depends heavily on `Pretty_print_c` and `Ast_cocci` constructors embedded in binding variants.

## Integration Points
`yes_pycocci.ml` uses these helpers when converting OCaml bindings into Python strings or `TermList` objects.

## Risks
Coverage depends on staying synchronized with `Ast_c.metavar_binding_kind`; unsupported variants currently fall back to `TODO` strings or `failwith` for `MetaNoVal`.

## Test/Build Signals
Compilation against current AST binding variants is the immediate signal. Runtime tests should confirm representative bindings stringify correctly.
