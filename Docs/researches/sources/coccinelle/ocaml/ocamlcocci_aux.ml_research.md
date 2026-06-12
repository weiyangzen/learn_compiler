# Research: sources/coccinelle/ocaml/ocamlcocci_aux.ml

## Purpose
This helper module converts bound C AST metavariable values into readable strings. It is a formatting bridge used when OCaml scripting wants string views of bound values rather than AST values.

## Important APIs/data structures
The public functions are `exprrep : Ast_c.expression -> string` and `stringrep : Ast_c.metavar_binding_kind -> string`. Internally, `caller` and `callernl` adapt `Pretty_print_c` printers to accumulate strings through callback parameters, and `stringrep` pattern-matches across many `Ast_c.Meta*Val` constructors.

## Control flow
Formatting starts by selecting a pretty-printer wrapper such as `call_pretty`, `call_pretty0`, or `call_pretty_nl`. `stringrep` then dispatches on the concrete metavariable binding kind and either returns a raw string, pretty-prints an AST fragment, formats positions specially, or fails on `MetaNoVal`.

## Dependencies
The module depends on `Ast_c`, `Common`, and `Pretty_print_c`. Its behavior is tightly coupled to the set of `Ast_c.metavar_binding_kind` constructors and the corresponding pretty-printer entry points.

## Integration points
`run_ocamlcocci.ml` uses `Ocamlcocci_aux.stringrep` when converting script arguments into `Coccilib.Str` or other string-oriented forms. This makes it part of the argument-marshalling path from matcher bindings into OCaml callbacks.

## Risks
The pattern match must stay synchronized with `Ast_c.metavar_binding_kind`; missing constructors will either not compile or lead to incomplete support. Several variants still use placeholder output such as `"TODO: <<postvallist>>"` and `"TODO: <<comvallist>>"`, which indicates incomplete formatting coverage.

## Test/build signals
There are no direct tests here. Build stability depends on the pretty-printer API and on exhaustive handling of `Ast_c` binding variants.
