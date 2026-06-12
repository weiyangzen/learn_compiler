# Research: sources/coccinelle/parsing_cocci/stmtlist.mli

## Purpose
`stmtlist.mli` publishes the AST-level normalization pass that rewrites statement-list metavariable placement in parsed Coccinelle rules.

## Important APIs/data structures
- `val stmtlist : Ast_cocci.rule -> Ast_cocci.rule`
- The interface operates on `Ast_cocci.rule`, making clear this module belongs after AST0 has already been lowered.

## Control flow
- Only a whole-rule transformation is exported, so callers invoke it as one pipeline stage.
- No helper functions are exposed, which keeps recursion and rewrite policy internal.

## Dependencies
- Depends only on the `Ast_cocci.rule` type at the interface level.

## Integration points
- Intended to be slotted into the normalized AST pass sequence after AST construction and before later analyses that consume `MetaStmtList`.

## Risks
- The interface gives no hint that the pass only handles a narrow pattern, so the surrounding pipeline documentation has to carry that expectation.

## Test/build signals
- Signature checking is the main build signal.
- Behavior is validated indirectly by higher-level rule parsing and matching tests.
