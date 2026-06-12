# Research: sources/coccinelle/ocaml/yes_prepare_ocamlcocci.mli

## Purpose
This interface exposes the full supported OCaml-scripting preparation pipeline, including code generation, dependency analysis, compilation, dynlink loading, and cleanup.

## Important APIs/data structures
Beyond the common prepare/load surface, it exports `ext`, compiler/runtime helpers (`sysdir`, `check_cmd`, `to_opt`, `check_runtime`), wrapper-code generators (`init_ocamlcocci`, `print_match`, `string_rep_binding`, `ast_rep_binding`, `manage_script_vars`, `print_iteration_code`, `prepare_mvs`, `prepare_generic_rule`, `prepare_rule`, `prepare_constraint`), dependency tooling (`find_cmifile`, `ModuleSet`, `approx_coccilib_deps`, `filter_dep`, `get_dir`, `parse_dep`, `dep_flag`), compilation/loading helpers, and `test`.

## Control flow
The interface implies a staged pipeline: generate wrapper ML text, determine compiler and library flags, compile an object, dynload it, and later clean it up.

## Dependencies
Type signatures expose dependencies on `Ast_cocci.metavar`, `Ast_cocci.mvinit`, `Ast_cocci.rule`, `out_channel`, `Hashtbl`, and `Set.S`. The combination shows that this module spans both AST-level code generation and host-toolchain orchestration.

## Integration points
This `.mli` is the contract used by whatever selects the supported implementation behind `prepare_ocamlcocci`. It also defines the surface used by tests or diagnostics that inspect registered OCaml scripting functions.

## Risks
The interface is broad and exposes many internal helpers, which increases compatibility obligations. Because several exported functions are implementation-oriented rather than purely abstract, callers can become coupled to generation details that are hard to change later.

## Test/build signals
The signature itself advertises compilation and dynlink responsibilities, making it a key build-related interface. If any of these helper contracts drift, OCaml-script preparation will fail early at compile time.
