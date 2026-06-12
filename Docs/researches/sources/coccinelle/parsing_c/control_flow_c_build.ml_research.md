# Research: sources/coccinelle/parsing_c/control_flow_c_build.ml
## Purpose
Builds the enriched CFG defined in `control_flow_c`, annotates loop nodes, detects dead code, and reports CFG-construction errors for functions, declarations, macro bodies, and selected top-level CPP constructs.

## Important APIs/data structures
- Public entry points are `ast_to_control_flow`, `deadcode_detection`, `annotate_loop_nodes`, and `report_error`.
- Internal state is carried by `xinfo`, `context_info`, `braceinfo`, label/braces counters, and the mutable graph `g`.
- Error handling uses the `error` variant and `Error` exception to represent unsupported constructs and malformed control contexts.

## Control flow
- `do_ast_to_control_flow` resets global builder state, creates a top node, dispatches by toplevel kind, and recursively constructs per-item graphs.
- `aux_statement` is the core recursive dispatcher over statement forms, creating labeled CFG nodes, control edges, brace tracking, and special after/fallthrough nodes.
- Specialized helpers handle `if`, `ifdef-if`, loops, switches, labels/gotos, returns, nested functions, and `#define` bodies; postpasses annotate loop nodes and flag orphan/dead nodes.

## Dependencies
- Directly depends on `Common`, `Ast_c`, `Control_flow_c`, `Lib_parsing_c`, `Visitor_c`, `Flag_parsing_c`, and parser/token position helpers.
- Uses mutable graph APIs from `Control_flow_c.G`.

## Integration points
- Consumes `Ast_c.toplevel` values from the parser and produces `Control_flow_c.cflow` graphs for CTL/matching/transformation layers.
- Reads global flags like `no_loops`, `no_gotos`, `label_strategy_2`, and verbosity toggles to alter CFG shape and diagnostics.
- Supports special handling for top-level macros, `#define` forms, namespaces, templates, and nested functions in structs.

## Risks
- Heavy use of semi-global mutable state (`g`, counters) means reentrancy and concurrency are poor fits.
- Many branches depend on token-list shape assumptions such as `tuple_of_listN`; malformed or newly introduced AST forms can raise `Impossible` or `Error`.
- Goto/label resolution and brace cloning are subtle; small changes can break AST reconstruction or CTL semantics.

## Test/build signals
- The paired `.mli` exports only a few stable functions, but behavioral surface is large and exercised by CFG-based analyses.
- Debug/verbose hooks (`verbose_cfg`, `debug_cfg`) and detailed `report_error` output indicate this file is expected to fail visibly during parser corpus runs when invariants are violated.
