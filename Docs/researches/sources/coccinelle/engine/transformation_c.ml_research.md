# Research: sources/coccinelle/engine/transformation_c.ml

## Purpose
This module performs AST-side application of matched SmPL transformations to concrete C control-flow nodes. It is the transformer-side instantiation of `Cocci_vs_c.COCCI_VS_C`.

## Important APIs/Data Structures
- `xinfo` mirrors the matcher isomorphism flags and adds `current_rule_name` plus witness `index`.
- `XTRANS.tin` holds current and inherited bindings for deterministic transformation.
- `clean_env` strips problematic type/local-variable metadata before environments are attached to rewritten tokens.
- `tag_with_mck` is the core mutation routine for attaching SmPL modifications and environments onto concrete tokens via `cocci_tag`.
- `distribute_mck` and the many `distribute_mck_*` helpers attach minus/context edits over compound AST fragments.
- `transform : string -> string list -> Lib_engine.metavars_binding -> Lib_engine.numbered_transformation_info -> Control_flow_c.cflow -> Control_flow_c.cflow` is the exported entry point.

## Control Flow
The file defines deterministic transformation combinators for the `Cocci_vs_c` functor. During rewriting, metavariable reads are validated against the current environment, but matching-style constraints are largely bypassed because the witness set is already fixed. `tag_with_mck` merges new edits with existing token tags, handling repeated removals, repeated context insertions, witness indices, and environment deduplication. `transform2` iterates numbered transformation triples, looks up each CFG node in `cflow#nodes`, runs `transform_re_node`, replaces the node in the CFG, and returns the updated flow graph.

## Dependencies
It depends on `Common`, `Control_flow_c`, `Visitor_ast`, `Visitor_c`, `Ast_cocci`, `Ast_c`, `Flag`, `Flag_matcher`, `Pretty_print_engine`, `Lib_parsing_c`, and the `Cocci_vs_c` functor. It also mutates `Ast_c.cocci_tag` metadata, so it is tightly bound to the parsed C representation.

## Integration Points
This module consumes `numbered_transformation_info` produced by `postprocess_transinfo.ml`. Its token tags and attached environments are later interpreted by downstream unparsing and diff generation in the wider Coccinelle pipeline.

## Risks
Conflict handling in `tag_with_mck` is complex and deliberately fails when incompatible edits land on the same token. Because edits are recorded by side effect in AST token metadata, partial transformation can leave mutated state if exceptions are raised mid-run. The transformer also depends on exact positional alignment between SmPL fragments and concrete AST ranges; mismatches lead to silent failure or conflict exceptions.

## Test/Build Signals
This module is central to semantic patch rewriting and is therefore exercised by normal `spatch` tests. The rich debug output and explicit conflict messages are strong signals that transformation conflicts were expected and are part of regression diagnosis.
