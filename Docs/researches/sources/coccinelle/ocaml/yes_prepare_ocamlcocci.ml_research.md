# Research: sources/coccinelle/ocaml/yes_prepare_ocamlcocci.ml

## Purpose
This is the full OCaml-scripting preparation and loading pipeline. It turns OCaml fragments embedded in semantic patches into compilable ML files, resolves their dependencies, compiles them, dynlinks them, and registers callable functions in `Coccilib`.

## Important APIs/data structures
The module exports capability state `ocaml_support = true`, file-extension selection `ext`, compiler discovery helpers `sysdir`, `check_cmd`, `to_opt`, and `check_runtime`, code-generation helpers such as `init_ocamlcocci`, `print_match`, `string_rep_binding`, `ast_rep_binding`, `manage_script_vars`, `print_iteration_code`, `prepare_mvs`, `prepare_generic_rule`, `prepare_rule`, `prepare_constraint`, and `prepare_fresh_id`, and toolchain helpers `find_cmifile`, `approx_coccilib_deps`, `filter_dep`, `get_dir`, `parse_dep`, `dep_flag`, `compile_*`, `load_obj`, `load_lib`, `load_libs`, `load_file`, `clean_file`, and `test`.

## Control flow
`prepare` scans the rule list, separates initialize/finalize/normal script rules plus OCaml constraint and fresh-id scripts, and returns `None` if nothing requires OCaml. Otherwise it writes a temporary ML file containing `open Coccilib`, iteration support code, virtual-variable initialization, generated wrapper functions, callback registration statements, and finalizer merge support. `load_file` then locates `coccilib.cmi`, computes extra dependencies via `ocamldep` and optional `ocamlfind`, compiles either native or bytecode artifacts, loads dependent libraries, and dynlinks the generated object. `clean_file` removes generated intermediates.

## Dependencies
The implementation depends on `Ast_cocci`, `Cocciconfig`, `Flag`, `Iteration`, `Data`, `Common`, `Stdcompat.String`, `Cmi_format`, `Types`, `Ident`, `Dynlink`, `Sys`, and external tools such as `ocamlc`, `ocamlopt`, `ocamldep`, and `ocamlfind`.

## Integration points
This module is upstream of `run_ocamlcocci.ml`: it generates the functions that `run_ocamlcocci` later invokes through `Coccilib.fcts`, `bool_fcts`, and `string_fcts`. It also relies on `coccilib.mli` as the compiled interface used during generated-code compilation and on `Iteration` and `Flag.defined_virtual_env` for runtime coordination.

## Risks
Much of the behavior is shell-command driven and string-generated, so quoting issues are explicitly acknowledged for paths with spaces. The dependency filter is heuristic, `approx_coccilib_deps` is only approximate, and dynlink failures are discovered late. The generated wrapper code also has many constructor-specific cases, so new metavariable forms can require synchronized updates.

## Test/build signals
This file contains the strongest build signals in the subset: compiler probing, dependency extraction through `ocamldep`, optional package resolution through `ocamlfind`, actual compilation commands, dynlink loading, and a `test` function that prints the functions registered in `Coccilib.fcts`.
