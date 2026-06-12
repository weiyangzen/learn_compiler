# Research: sources/coccinelle/engine/postprocess_transinfo.ml

## Purpose
This module cleans and augments raw transformation witness information after matching. It trims unused bindings, generates fresh metavariable values, and groups equivalent witness trees under stable indices for transformation.

## Important APIs/Data Structures
- `extra_counter`, `reset_fresh_counter`, `get_extra`, and `get_seeded` manage fresh-name generation.
- `get_vars` extracts free and fresh metavariables from `Lib_engine.Match` predicates.
- `process_tree` computes per-tree fresh-variable environments.
- `collect_used_after` builds the environments preserved for later rules.
- `numberify` groups equivalent witnesses by environment and predicate equality.
- `process` is the exported entry point.

## Control Flow
`process` first calls `process_tree` over each witness tree to retain only used variables and synthesize fresh bindings. Fresh identifiers come from stdin, deterministic seeds, concatenated seed fragments, or OCaml/Python script execution depending on the `Ast_cocci` fresh-variable descriptor. Then `numberify` assigns shared indices to equivalent `(node, env, predicate)` triples. Finally `collect_used_after` computes the reduced environments that later rules can inherit.

## Dependencies
It depends on `Ast_cocci`, `Ast_c`, `Lib_engine`, `Parse_c`, `Parser_c`, `Run_ocamlcocci`, `Pycocci`, `Dumper`, `Common`, and `Stdcompat`. Script-generated fresh IDs create integration with both OCaml and Python scripting runtimes.

## Integration Points
This module sits between rule matching and transformation. The transformer consumes the `numbered_transformation_info` it produces, while iterative rule execution uses the reduced environments it returns as inherited bindings for later rules.

## Risks
Interactive `read_line` fallback for fresh IDs can block if upstream invocation does not manage stdin correctly, which is why `enter.ml` redirects stdin from `.var` files. Script-based fresh generation can fail due to missing parameter bindings or unsupported languages. Equality grouping relies on the caller-supplied `same_env` relation, so incorrect environment comparison can merge or split witnesses incorrectly.

## Test/Build Signals
There are no dedicated tests here, but iteration and fresh metavariable workflows depend on it. The explicit stdin integration and script-language branches are strong indicators that real regression coverage should include seeded fresh identifiers and script-generated names.
