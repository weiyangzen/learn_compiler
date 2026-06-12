# Research: sources/coccinelle/parsing_cocci/unitary_ast0.ml

## Purpose
`unitary_ast0.ml` discovers which AST0 metavariables are used exactly once in minus code and updates their purity/unitary annotations. The pass distinguishes unitary from nonunitary uses and propagates that information rule by rule.

## Important APIs/data structures
- `do_unitary : Ast0_cocci.parsed_rule list -> Ast0_cocci.parsed_rule list` is the active exported pass.
- `get_free` builds a `Visitor_ast0` combiner that collects free metavariable occurrences under either `minus_checker` or `plus_checker`.
- `collect_unitary_nonunitary` and `detect_unitary_frees` compute occurrence multiplicity, including special handling for disjunctions.
- `update_unitary` rebuilds AST0 nodes, converting metavariable purity flags to `Pure`, `PureContext`, `Context`, or `Impure`.
- The pass walks `MetaId`, `MetaExpr`, `MetaType`, `MetaParam`, `MetaDecl`, `MetaStmt`, `MetaStmtList`, and related position/comment metadata.

## Control flow
- `do_unitary` iterates rules from the end toward the front so it can track names used in later rules.
- For each `CocciRule`, it collects free metavariables from minus code and plus code separately.
- Variables mentioned in plus code, later rules, or outside the local metavariable set are filtered out of the unitary set.
- `update_unitary` rebuilds the minus slice with refined purity annotations and enforces that comment metavariables are used only once.
- Script-rule variants bypass the analysis unchanged.

## Dependencies
- Uses `Ast0_cocci`, `Ast_cocci`, `Visitor_ast0`, and `Visitor_ast0_types`.
- Reads global flags `Flag.sgrep_mode2`.
- Uses `Ast.cstr_fold` to descend into constraints and script parameters.

## Integration points
- This pass belongs after parsing and before later matching logic that interprets metavariable purity/unitarity.
- Because it only rewrites the minus side inside `CocciRule`, later phases reading plus-side purity must not expect changes here.

## Risks
- The unitary analysis is syntactic and heuristic, especially around disjunctions and whencode clauses.
- Failure is fatal for repeated comment metavariables.
- The logic is sensitive to the exact rule ordering because later-rule uses remove earlier unitary status.

## Test/build signals
- Compilation gives strong coverage because the file touches many AST0 metavariable forms.
- Behavioral validation is indirect through matching correctness when pure vs impure metavariables matter.
