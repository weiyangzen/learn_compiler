# Research: sources/coccinelle/ocaml/ocamlcocci_aux.mli

## Purpose
This interface exposes the minimal string-conversion helpers used by the OCaml scripting runtime.

## Important APIs/data structures
The entire public surface is `exprrep` for pretty-printing expressions and `stringrep` for converting any `Ast_c.metavar_binding_kind` into a string form.

## Control flow
The interface is declarative. The intended call pattern is to invoke `exprrep` or `stringrep` during argument marshalling or diagnostics rather than manipulating pretty-printer callbacks directly.

## Dependencies
The signatures depend on `Ast_c.expression` and `Ast_c.metavar_binding_kind`, showing that the module is tied to bound C AST values rather than generic text formatting.

## Integration points
`run_ocamlcocci.ml` is the obvious consumer, because it needs string forms for script arguments and constraint execution. The interface also isolates callers from the internal `Pretty_print_c` callback conventions used by the implementation.

## Risks
The surface is tiny but semantically dense: if `stringrep` changes formatting conventions, script code that compares strings or expects normalized pretty-printing can change behavior silently.

## Test/build signals
Compilation against `Ast_c` is the main signal. Any upstream AST binding changes that affect the implementation would surface through this interface quickly because there are only two exported entry points.
