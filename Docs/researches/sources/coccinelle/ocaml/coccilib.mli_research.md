# Research: sources/coccinelle/ocaml/coccilib.mli

## Purpose
This interface is the public OCaml scripting surface for Coccinelle. It combines a large re-export layer for parser, AST, utility, and SmPL modules with a smaller custom API that OCaml scripts call at runtime through `Coccilib`.

## Important APIs/data structures
The file exposes module signatures for `Token_c`, `Ast_c`, `Parse_c`, `Parser_c`, `Lexer_c`, `Pretty_print_c`, `Lib_parsing_c`, `Visitor_c`, `Regexp`, `Cocciconfig`, `Flag`, `Flag_parsing_c`, `Iteration`, `Commands`, `Common`, `Ast_cocci`, `Ast0_cocci`, and `Dumper`. Its custom scripting layer defines `type pos`, `type param_type`, function registries `fcts`, `bool_fcts`, `string_fcts`, merge hooks `variables_to_merge` and `merged_variables`, construction helpers such as `make_expr`, `make_stmt`, `make_type`, and reporting helpers such as `print_todo`, `print_link`, `print_main`, and `print_sec`. The nested `Ana` module wraps `Externalanalysis` around `pos`.

## Control flow
This is an interface-only file, so control flow is declarative. The important runtime contract is that generated or loaded OCaml scripts register callbacks in the hash tables and exchange values using `param_type`; callers then use the construction, printing, and analysis helpers exported here.

## Dependencies
Dependencies are explicit in the re-exported modules and in the custom types. `param_type` depends heavily on `Ast_c` nodes and `Token_c` comment tokens, while `Ana` depends on `Externalanalysis`. The helper constructors depend on `Common.filename` and C parser/AST machinery.

## Integration points
`run_ocamlcocci.ml` converts bound metavariables into `Coccilib.param_type` values and looks up callbacks in `fcts`, `bool_fcts`, and `string_fcts`. `yes_prepare_ocamlcocci.ml` generates code that opens `Coccilib` and registers functions into those tables. External-analysis predicates are surfaced to scripts through `Coccilib.Ana`.

## Risks
This file is a very broad API surface, so small signature changes can break generated scripts, dynlinked code, or internal helpers. The mix of raw AST types and string-based constructors also increases coupling to parser internals. The callback tables are string-keyed, so rule-name mismatches fail only at runtime.

## Test/build signals
The file itself provides no tests. Build signals are indirect: `yes_prepare_ocamlcocci.ml` searches for `coccilib.cmi`, compiles generated ML against it, and dynlinks the result, so interface consistency is required for OCaml scripting to work at all.
