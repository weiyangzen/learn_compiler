# Research: sources/coccinelle/ocaml/coccilib.ml

## Purpose
This module is the OCaml scripting support library exposed to Coccinelle semantic patches. It provides typed wrappers for metavariable values, parsing helpers for constructing AST fragments, output helpers, execution control hooks, and access to external analysis results.

## Important APIs/Data Structures
- `type pos` models source positions with both current-element and file-local coordinates.
- `type param_type` enumerates the possible OCaml-side metavariable payloads.
- Function tables `fcts`, `bool_fcts`, and `string_fcts` support registered callback dispatch.
- AST construction helpers: `make_ident`, `make_expr`, `make_expr_with_env`, `make_stmt`, `make_stmt_with_env`, `make_type`, `make_pragmainfo`, `make_listlen`, `make_full_position`, `make_position`.
- Match-control refs and functions: `inc_match`, `include_match`, `exited`, `exit`.
- Context accessors: `dir`, `files`, `cocci_version`.
- Org-mode output helpers: `print_todo`, `print_link`, `print_safe_*`, `print_main`, `print_sec`, `print_secs`.
- `module Ana` exposes external analysis results APIs.

## Control Flow
The parsing helpers generate temporary C files, parse them through the normal C parser, type-annotate the resulting program, and extract the desired statement or expression node. Output helpers format source positions into org-mode links. Match-control refs let script code either retain or discard the current environment and abort processing of the current file. `Ana` is a façade over `Externalanalysis`, forwarding lookup and predicate operations while translating from `pos` records to file/coordinate arguments.

## Dependencies
It depends on `Common`, `Exposed_modules`, `Str`, `Parse_c`, `Type_annoter_c`, `Lib_parsing_c`, `Ast_c`, `Flag`, `Cocciconfig`, `Externalanalysis`, and project-specific token and AST types. It is deeply integrated with the parser and runtime context.

## Integration Points
`install.txt` explicitly mentions that `coccilib.cmi` is installed to support OCaml scripting in SmPL. `enter.ml` configures OCaml runtime search paths and loads parse handlers that interact with the scripting environment. The documentation Makefile also targets this module directly.

## Risks
The AST-construction helpers write temporary files and invoke the full parser/type annotator, so they are relatively heavyweight and sensitive to parser behavior. Script authors can influence match retention and file abortion through mutable refs, which is powerful but stateful. The exported callback tables are global hash tables and require careful naming discipline by consumers.

## Test/Build Signals
Successful generation of `coccilib.cmi` and `ocamldoc` output is an explicit build signal. Runtime validation comes from OCaml-script-enabled semantic patches and from external-analysis integrations exercised through `Ana`.
