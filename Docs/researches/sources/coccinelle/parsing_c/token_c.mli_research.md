# Research: sources/coccinelle/parsing_c/token_c.mli

## Purpose
`token_c.mli` publishes the reduced comment/CPP token vocabulary that can be stored in the AST independently of parser-generated token definitions.

## Important APIs/data structures
- `cppcommentkind` and `ifdef`: exported enums describing preserved CPP/comment contexts.
- `info = Common.parse_info`
- `token = token_tag * info`
- `token_tag = TCommentSpace | TCommentNewline | TComment | TCommentCpp of cppcommentkind`
- `comment_like_token = token`
- `info_of_token`, `str_of_token`

## Control flow
- The interface has no runtime logic.
- It defines a compact, dependency-light contract for comment-like tokens and accessors.

## Dependencies
- `Common.parse_info`

## Integration points
- Shared by AST-adjacent code that must preserve comments or commented-out CPP regions.
- Coupled to the implementation in `token_c.ml` and to consumers such as `token_views_c`.

## Risks
- The signature is intentionally narrow; extending preserved token kinds is a breaking change for match-heavy consumers.

## Test/build signals
- Interface/implementation signature checks are the direct signal.
- Indirect runtime signal comes from comment/CPP preservation flows in parsing and pretty printing.
