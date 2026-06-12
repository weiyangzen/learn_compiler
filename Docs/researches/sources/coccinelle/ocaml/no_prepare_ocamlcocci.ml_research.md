# Research: sources/coccinelle/ocaml/no_prepare_ocamlcocci.ml

## Purpose
This is the fallback implementation used when OCaml scripting support is unavailable. It detects whether a semantic patch requires OCaml scripting and rejects those cases with explicit failures.

## Important APIs/data structures
The file defines `ocaml_support = false`, exceptions `CompileFailure` and `LinkFailure`, traversal logic in `do_toplevel`, and the public functions `prepare`, `prepare_simple`, `load_file`, `clean_file`, and `test`. `do_toplevel` is built with `Visitor_ast.V.combiner_top_level` and inspects many `Ast_cocci` meta-node forms for OCaml script constraints.

## Control flow
`prepare` scans the rule list, returns `true` as soon as it sees OCaml script rules or OCaml-constrained metavariables, and then fails with `"OCaml scripting is unsupported."` if any such requirement exists; otherwise it returns `None`. `prepare_simple` always fails. `load_file`, `clean_file`, and `test` are inert no-ops.

## Dependencies
The implementation depends on `Ast_cocci` for rule and metavariable forms and on `Visitor_ast` for traversal. It also uses `Ast.get_constraints`, `Ast.get_pos_var`, and `Ast.unwrap` helpers to inspect constraint-bearing nodes.

## Integration points
This file mirrors the public surface of `yes_prepare_ocamlcocci.ml`, allowing higher-level code to choose an implementation without changing call sites. It is effectively the negative capability branch behind `prepare_ocamlcocci.mli`.

## Risks
The detection logic enumerates many meta-node constructors manually. If new constraint-carrying forms are added elsewhere and not reflected here, unsupported OCaml scripting requirements could be missed. The stubbed no-op cleanup and load functions are safe only if callers always gate real scripting work on `ocaml_support`.

## Test/build signals
The clearest signal is the explicit `ocaml_support` flag and the exception-throwing `prepare_simple`. This file is primarily a build-configuration compatibility layer rather than a tested runtime feature.
