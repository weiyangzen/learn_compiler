# Research: sources/coccinelle/parsing_cocci/stmtlist.ml

## Purpose
`stmtlist.ml` lifts a lone `MetaStmtList` out of a block body into the opening brace position and replaces the original body content with dots. The comment states the goal explicitly: move a `MetaStmtList`, if present, up into `{` and replace the body by `...`, only for minus code.

## Important APIs/data structures
- `stmtlist : Ast_cocci.rule -> Ast_cocci.rule` is the exported pass.
- `adjust_brace_and_body` detects the exact pattern of a sequence/function body containing one atomic `MetaStmtList`.
- `statement` is the rebuilder hook that rewrites `Ast.Seq` and `Ast.FunDecl`.
- `stmtlist_rebuilder` is created via `Visitor_ast.rebuilder`.

## Control flow
- `stmtlist` skips script-rule variants and only rewrites `Ast.CocciRule`.
- For each top-level rule element, `stmtlist_rebuilder.rebuilder_top_level` descends through the tree.
- When a block or function body is encountered, `adjust_brace_and_body` checks whether the body is exactly one atomic `MetaStmtList`.
- If matched, the pass rewrites the left brace into `Ast.AsRe(lbrace, meta)` and replaces the body with a synthetic `Ast.Dots(...)`.

## Dependencies
- Uses `Ast_cocci` constructors and wrapping helpers.
- Uses `Visitor_ast.rebuilder` to avoid hand-written recursion over the entire rule.

## Integration points
- This is a normalized AST pass over `Ast_cocci.rule`, so it belongs after AST0-to-AST translation.
- Downstream code that expects statement-list metavariables to be attached to braces rather than buried in bodies depends on this transformation.

## Risks
- The pattern match is intentionally strict; slightly different body shapes are left untouched.
- The body replacement drops the original atomic wrapper and injects dots, so any consumer depending on the original body shape must run before this pass.
- Only `Seq` and `FunDecl` are handled explicitly.

## Test/build signals
- Compilation validates the `Ast_cocci` constructors used here.
- There are no local tests, so confidence comes from end-to-end parser/matcher runs where statement-list metavariables appear in blocks or functions.
