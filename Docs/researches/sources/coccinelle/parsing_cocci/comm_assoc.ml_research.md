# Research: sources/coccinelle/parsing_cocci/comm_assoc.ml

## Purpose
`comm_assoc.ml` applies the `comm_assoc` isomorphism to parser-level expressions. It rewrites eligible `E op ...` binary forms into `Nested(E, op, ...)` so later matching can treat associative and commutative operators specially.

## Important APIs/Data Structures
The sole exported function is `comm_assoc`. Internally, the main helpers are `comm_assoc_arith`, `comm_assoc_logical`, `is_comm_assoc`, `is_minus`, `is_context`, `nopos`, `nopos_op`, and `process_binops`. The relevant data structures are `Ast0_cocci.expression`, `Ast0.Binary`, `Ast0.Nested`, `Ast0.Edots`, and operator wrappers that decode into `Ast_cocci` arithmetic or logical operator constructors.

## Control Flow
`comm_assoc` first checks whether the `"comm_assoc"` isomorphism has been dropped for the current rule. If not, it rebuilds every top-level item with a visitor whose expression hook looks for binary expressions whose right-hand side is dotted. Rewriting only happens when the operator is one of a hard-coded associative/commutative forms, the modification mode is all-minus or all-context in the right places, and there are no position variables or interfering `when` clauses. Otherwise the original expression is preserved and a warning is printed for blocked rewrites.

## Dependencies
The module depends on `Ast_cocci`, `Ast0_cocci`, `Visitor_ast0`, `Visitor_ast0_types`, `Unparse_ast0`, `Common.pr2`, and `Flag.sgrep_mode2`. It is fully on the parser-side AST and does not require semantic `Ast_cocci.rule` construction.

## Integration Points
This pass belongs before `ast0toast`, because `Nested` is described as unused prior to this phase and later conversion explicitly handles `Ast0.Nested`. It also interacts with rule-level dropped-isomorphism bookkeeping and parser diagnostics.

## Risks
The rewrite conditions are intentionally strict. Position variables, mixed modifications, and `whencode` payloads suppress the optimization, so subtle upstream parse changes can alter whether nesting occurs. The operator whitelist is also closed; unsupported operators will silently remain ordinary binaries even if future semantics would want them treated associatively.

## Test/Build Signals
The comments describe the transformation clearly enough to derive focused tests: successful rewrites for `+`, `*`, bitwise/logical associative operators, and rejection when positions or `when` clauses are present. Build risk is low to moderate because the module only touches a narrow slice of `Ast0_cocci` expression variants.
