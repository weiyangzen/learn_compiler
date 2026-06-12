# Research: sources/coccinelle/parsing_cocci/check_meta.ml

## Purpose
`check_meta.ml` validates metavariable usage across the minus and plus halves of a semantic patch rule before conversion to `Ast_cocci`. It ensures declared metavariables are actually used, inherited variables are referenced legally, positional variables are tracked, and plus code does not introduce metavariables that never occur in minus/context code.

## Important APIs/Data Structures
The key API is `check_meta`. Internally, the module uses hash tables keyed by `Ast.meta_name` to track freshness and usage, a global `fresh_table` for fresh identifiers, and recursive walkers over `Ast0_cocci` structures such as `ident`, `expression`, `typeC`, `statement`, and `top_level`. Supporting routines `positions`, `dup_positions`, `make_table`, `check_all_marked`, and `check_both_marked` encode the main consistency rules.

## Control Flow
`check_meta` partitions declared metavariables into fresh IDs, error metavariables, inherited declarations, and regular declarations. It then walks minus/context code first, marking used entries and validating position-variable constraints, runs extra passes to collect referenced position metavariables and reject duplicates, warns on unused declarations, and finally walks plus code with a slightly different allowed-variable table. The last phase enforces that any metavariable appearing in plus code must also have been required in minus/context code.

## Dependencies
The file depends directly on `Ast0_cocci`, `Ast_cocci`, `Visitor_ast0`, and `Visitor_ast0_types`. It also references `Common`, `Free_vars.collect_all_refs.Visitor_ast`, `Stdcompat.Hashtbl`, and parser metadata helpers on `Ast0`. From the listed files, it consumes the semantic declaration taxonomy from `ast_cocci` and operates on parser trees later lowered by `ast0toast`.

## Integration Points
This module is a gatekeeper between parsing and AST lowering. It should run on `Ast0_cocci.rule` values after parsing/normalization passes such as `comm_assoc` or `commas_on_lists`, but before `ast0toast` packages the final semantic rule. Its warnings and exceptions determine whether malformed semantic patches proceed deeper into the pipeline.

## Risks
The module uses many exhaustive recursive matches and several `failwith "unexpected code"` branches for forms that earlier passes are expected to eliminate. If normalization order changes, those branches become crash points. The reliance on mutable global tables and a global `warned` accumulator also makes reentrancy and concurrency more fragile than a purely functional checker.

## Test/Build Signals
There are no unit tests in the file, but the logic is full of user-visible diagnostics and hard failures, so parser integration tests should cover unused metavariables, fresh metavariable usage, inherited metavariable reachability, duplicate positional variables, and plus-only declarations. Build-wise, the checker depends on a stable `Ast0_cocci` node set because nearly every variant family is traversed explicitly.
