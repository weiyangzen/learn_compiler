# Research: sources/coccinelle/ocaml/run_ocamlcocci.mli

## Purpose
This interface defines the runtime entry points for executing OCaml semantic-patch callbacks, OCaml constraints, and OCaml fresh-identifier generators.

## Important APIs/data structures
The main function `run` takes declared script metavariables, actual `Ast_c.metavars_binding`, a list of fresh script-variable names, a rule name, and source code text, and returns final `Ast_c.metavar_binding_kind` values for script variables. The auxiliary functions `run_constraint` and `run_fresh_id` execute boolean and string-returning callbacks.

## Control flow
At the API level the flow is simple: look up a registered function by name, feed it converted arguments, and collect either mutated script-variable values, a boolean, or a string.

## Dependencies
The signatures expose direct dependencies on `Ast_cocci.script_meta_name`, `Ast_cocci.meta_name`, `Ast_cocci.metavar`, `Ast_cocci.mvinit`, and `Ast_c.metavars_binding`. That places the module at the boundary between semantic-patch compilation metadata and runtime matching results.

## Integration points
The interface is paired with generated code from `yes_prepare_ocamlcocci.ml`, which populates `Coccilib` hash tables under the rule names that these functions later resolve.

## Risks
The API is intentionally low-level and name-driven. Consumers must ensure that declarations, runtime bindings, and generated wrappers stay aligned; otherwise failures occur only when invoking the callback.

## Test/build signals
The narrow three-function surface is a good build signal for the scripting runtime. If call signatures or binding types change, downstream code will break quickly at compile time.
