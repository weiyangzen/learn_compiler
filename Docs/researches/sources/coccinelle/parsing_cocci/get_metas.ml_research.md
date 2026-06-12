# Research: sources/coccinelle/parsing_cocci/get_metas.ml

## Purpose
This module rewrites unattached metavariable tags in the `Ast0_cocci` tree into explicit `As*` wrapper nodes such as `AsExpr`, `AsStmt`, and `AsDecl`. Its job is to normalize parser output so metavariable attachments become structurally explicit before later passes consume the tree.

## Important APIs/data structures
- `mcode`: separates position metavariables from non-position metavariables on a token.
- `bind`, `multibind`, `map_split_bind`: helper combinators for merging attached metadata gathered during traversal.
- Visitor callbacks `ident`, `expression`, `typeC`, `declaration`, `initialiser`, `param`, `statement`: each converts matching meta tags into an explicit `Ast0.As*` wrapper.
- `res`: a `Visitor_ast0.combiner_rebuilder` configured to propagate and consume metavariable tags.
- `process : Ast0_cocci.rule -> Ast0_cocci.rule`: normalizes top-level rules.
- `process_anything : Ast0_cocci.anything -> Ast0_cocci.anything`: same normalization for arbitrary tagged nodes.

## Control flow
1. The visitor traverses an `Ast0` subtree bottom-up.
2. Each callback receives `(metas, node)` from children.
3. It partitions tags it knows how to attach from tags that must stay pending.
4. Known tags are rewritten into explicit wrappers around the current node.
5. Unknown leftover tags continue upward.
6. `do_process` checks the root result; if unconsumed tags remain, it raises an error naming unattached metavariables and the source line.

## Dependencies
- `Ast_cocci`, `Ast0_cocci`, `Visitor_ast0`, and `Visitor_ast0_types` provide the ASTs and traversal framework.
- The file relies on `Ast0.rewrap`, `Ast0.unwrap`, positional accessors, and meta-tag constructors such as `IdentTag`, `ExprTag`, `StmtTag`, `DeclTag`, and `MetaPosTag`.

## Integration points
- Runs after parsing and before later transformations that expect `AsExpr`/`AsStmt`/`AsDecl` nodes instead of floating meta tags.
- Error strings refer to rule line numbers, so this module contributes directly to parse-time diagnostics.
- `process_anything` suggests reuse by subsystems that manipulate fragments rather than complete rules.

## Risks
- Any new `Ast0` metavariable-bearing constructor must be added manually; otherwise tags may leak upward and fail late.
- Several conversions are type-specific and narrow, eg `MetaParamList` gets special handling tied to `MetaExprList`.
- The module intentionally does not use the `Ast0` visitor comments mention, so future AST evolution may require more hand-maintained cases.
- Failure is eager: leftover unattached metavariables abort processing rather than being tolerated.

## Test/build signals
- The `process`/`process_anything` API is small and deterministic, which makes it suitable for parser regression tests even though none are defined here.
- Line-based failure messages are built into `do_process`, indicating expected validation through parse-time error reporting.
- The paired `.mli` constrains the surface area to these two normalization entrypoints.
