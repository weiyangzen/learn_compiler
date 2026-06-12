# Research: sources/coccinelle/parsing_cocci/test_exps.ml

## Purpose
`test_exps.ml` marks expressions that occur in boolean-test positions inside SmPL so test-only isomorphisms can be applied safely. The comments mention examples like `X != NULL => X` and coordination with `cocci_vs_c3.ml`.

## Important APIs/data structures
- `process : Ast0_cocci.rule -> Ast0_cocci.rule` maps the pass over an AST0 rule.
- `process_anything : Ast0_cocci.anything -> Ast0_cocci.anything` offers the same rewrite for generic tagged fragments.
- `process_exp` sets `Ast0.set_test_pos` and `Ast0.set_test_exp` on expressions, recursing through parentheses and disjunctions.
- `set_test_poss` is a `Visitor_ast0.rebuilder_default` configured with custom `expr` and `stmt` hooks.

## Control flow
- `process_exp` marks the expression itself, then descends into a limited set of expression forms that preserve test-expression context.
- The custom expression hook rewrites conditionals, logical `&&`/`||`, and unary `!` so their operands inherit test context.
- The statement hook handles control-flow guards: `if`, `while`, `do`, `for`, plus `WhenNotTrue` and `WhenNotFalse` in dots/nest whencode clauses.
- `process` applies the rebuilder across all top-level nodes in the rule.

## Dependencies
- Uses `Ast0_cocci`, `Ast_cocci`, `Visitor_ast0`, and `Visitor_ast0_types`.
- Relies on AST0 mutators `set_test_pos` and `set_test_exp`.

## Integration points
- This pass should run after parsing and before isomorphism expansion or matching steps that inspect test-expression annotations.
- `process_anything` lets tools that work on isolated AST0 fragments reuse the same marking logic.

## Risks
- Coverage is intentionally selective; expressions not reached through the explicit cases remain unmarked even if later logic might treat them as boolean-ish.
- The pass mutates annotation state on AST0 nodes, so ordering matters if other passes clone or strip nodes.
- Comments note uncertainty around non-`InitExpr` while-declaration initializers used as booleans.

## Test/build signals
- The parser regression suite provides indirect signal because test-expression positions appear in real SmPL rules.
- Build-time checks cover the visitor interface and AST constructor names used in the guard-pattern matches.
