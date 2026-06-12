# Research: sources/coccinelle/parsing_c/token_c.ml

## Purpose
`token_c.ml` defines a reduced token type for comment-like and CPP-passed tokens that must be preserved in AST metadata without introducing circular dependencies on the parser-generated token type.

## Important APIs/data structures
- `type cppcommentkind`:
  - `CppDirective`
  - `CppIfDirective of ifdef`
  - `CppAttr`
  - `CppMacro`
  - `CppPassingNormal`
  - `CppPassingCosWouldGetError`
  - `CppPassingExplicit`
- `type ifdef = IfDef | IfDef0 | Else | Endif | Other`: coarse CPP branch classification.
- `type info = Common.parse_info`
- `type token = token_tag * info`
- `type token_tag = TCommentSpace | TCommentNewline | TComment | TCommentCpp of cppcommentkind`
- `type comment_like_token = token`
- `info_of_token`, `str_of_token`: simple accessors.

## Control flow
- The executable portion is intentionally small:
  - `info_of_token = snd`
  - `str_of_token` reads the stored source text from `Common.parse_info`.
- Most of the file is design commentary explaining why this reduced token layer exists separately from `Parser_c.token`.

## Dependencies
- `Common.parse_info` for token payloads.
- Conceptual dependency on the parser/AST layering: this module exists specifically to avoid AST <-> parser circularity.

## Integration points
- `Ast_c` can store comment-like/passed-CPP token information through this reduced token type.
- `token_views_c` converts parser tokens into comment tokens via `TCommentCpp`.
- Pretty printing and matching/transformation logic can inspect nearby CPP-passed/comment tokens preserved through this abstraction.

## Risks
- The token set is deliberately partial; it only models comment-like payloads, so clients needing a full lexical vocabulary must stay on `Parser_c.token`.
- Any addition to the kinds of comment/passed tokens that should survive into the AST requires synchronized updates here and in consumers.
- The design relies on `Common.parse_info` rather than richer `Ast_c.info`, so some metadata is intentionally absent.

## Test/build signals
- No dedicated tests are present in this file.
- Build-time consumers include modules that pattern-match on `Token_c.cppcommentkind` and `Token_c.ifdef`, especially `token_views_c`.
