# Research: sources/coccinelle/ocaml/exposed_modules.ml

## Purpose
This implementation exposes a curated set of internal Coccinelle modules to OCaml scripts by aliasing them under stable names. It is the concrete module bundle behind the scripting environment.

## Important APIs/data structures
The file defines module aliases for the parsing stack (`Token_c`, `Ast_c`, `Parse_c`, `Parser_c`, `Lexer_c`, `Pretty_print_c`, `Lib_parsing_c`, `Visitor_c`), global utilities (`Regexp`, `Cocciconfig`, `Flag`, `Flag_parsing_c`, `Iteration`, `Commands`, `Common`), SmPL ASTs (`Ast_cocci`, `Ast0_cocci`), and `Dumper`.

## Control flow
There is no executable control flow. Loading this compilation unit simply binds each exposed module name to its underlying implementation module.

## Dependencies
Every alias depends directly on the named implementation module in adjacent subsystems such as `parsing_c`, `globals`, `commons`, and `parsing_cocci`. The comments document those source locations and effectively define the intended origin of each alias.

## Integration points
`coccilib.mli` presents a typed public view that mirrors these exposed modules. Generated OCaml scripts can `open Coccilib` and reach these modules through the scripting library packaging used by `yes_prepare_ocamlcocci.ml`.

## Risks
Because this is a straight alias layer, drift between this file and `exposed_modules.mli` can produce confusing compile errors. Exposing internal modules so broadly also hardens internal names into script-facing contracts, which raises compatibility costs for refactors.

## Test/build signals
The main build signal is successful compilation against the matching `.mli`. There are no dedicated tests here; any breakage is likely to appear when `coccilib` or dynlinked OCaml scripts are compiled.
