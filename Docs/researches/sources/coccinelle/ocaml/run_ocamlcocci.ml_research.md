# Research: sources/coccinelle/ocaml/run_ocamlcocci.ml

## Purpose
This module is the runtime bridge between matcher-produced metavariable bindings and registered OCaml script functions. It converts bindings into `Coccilib.param_type` values, invokes rule callbacks, and returns updated script-variable bindings.

## Important APIs/data structures
Key helpers are `string_value`, `string_binding`, and `ast_binding`. The public entry points are `run`, `run_constraint`, and `run_fresh_id`. The implementation maps `Ast_c.Meta*Val` variants into `Coccilib` constructors such as `Str`, `Expr`, `Stmt`, `Pos`, `Com`, `AssignOp`, and `BinaryOp`.

## Control flow
`run` first looks up concrete bindings in the `ve` environment by rule/meta name pair, then constructs the positional argument list from declared script metavariables and initializers. It initializes mutable script-variable refs, enables match inclusion, clears `Coccilib.exited`, resolves the rule callback in `Coccilib.fcts`, runs it, and returns the final dereferenced script-variable values. `run_constraint` and `run_fresh_id` take the lighter path of stringifying arguments and calling functions in `bool_fcts` or `string_fcts`.

## Dependencies
The module depends on `Common`, `Ast_c`, `Ast_cocci`, `Token_c`, `Ocamlcocci_aux`, and especially the callback tables and constructors defined by `Coccilib`.

## Integration points
It is the consumer of code generated and registered by `yes_prepare_ocamlcocci.ml`. It also relies on the binding formats produced by the matching engine and on `ocamlcocci_aux` for normalized string representations.

## Risks
Failures are mostly late-bound: missing rule names, undeclared bindings, or incompatible `param_type` expectations raise exceptions at runtime. Some binding forms are explicitly rejected for AST representation, and missing values for required OCaml metavariables are fatal. The optional `code` argument to `run` is unused, which suggests API drift or latent coupling elsewhere.

## Test/build signals
There are no embedded tests, but successful execution depends on the contract alignment among matcher bindings, generated wrappers, and `Coccilib` registries. The companion `.mli` makes this runtime bridge a narrow, testable API surface.
