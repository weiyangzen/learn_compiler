# Research: sources/coccinelle/parsing_c/comment_annotater_c.ml
## Purpose
Attaches comment-like lexer tokens to neighboring AST tokens by mutating the shared `Ast_c.info.comments_tag` refs, giving later passes access to before/after comment context without changing AST shape.

## Important APIs/data structures
- `annotate_program` is the only exported entry point and works by side effect over token/AST shared `info` values.
- `is_comment_or_space_or_stuff` filters tokens that are absent from the AST but still relevant for comment attachment.
- `convert_relevant_tokens` maps parser tokens into `Token_c.comment_like_token * Common.parse_info` pairs for `Ast_c.comments_around`.

## Control flow
- First pass groups comment/space tokens before each AST token using `Common.exclude_but_keep_attached`.
- Second pass reverses the token stream to reuse the same grouping logic for after-comments.
- Final merge iterates pairwise over both views, converts relevant tokens, and writes `mbefore`/`mafter` into each token’s shared `comments_tag`.

## Dependencies
- Uses `Common`, `Token_c`, `Token_helpers`, `Parser_c`, and `Ast_c`.
- Relies on the invariant that parser tokens and AST nodes share the same mutable `info` refs.

## Integration points
- Feeds comment-aware unparsing and any analysis that needs preserved comments.
- Depends on parser token classification matching `Token_helpers.is_not_in_ast`.

## Risks
- The logic is intentionally proximity-based, not semantic; comments are attached to nearest tokens rather than higher-level constructs.
- If token/AST `info` sharing changes, the side-effect model silently breaks.
- Assertions assume token lists remain aligned between before and after collection phases.

## Test/build signals
- The `.mli` exposes only `annotate_program`, so API drift is easy to detect at compile time.
- Runtime confidence depends on parser/tokenization integration and preserved comments in downstream unparsing rather than dedicated tests in this file.
