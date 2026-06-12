# Research: sources/gcc/gcc/m2/mc-boot/GmcComment.h

## Purpose

`GmcComment.h` defines the public API for comment descriptors used by the bootstrap Modula-2 lexer and parser. It abstracts comment creation, text accumulation, classification, and one-time retrieval without exposing the descriptor layout.

## Important APIs/data structures

- `typedef void *mcComment_commentDesc`
  - Opaque comment handle.
- Creation and accumulation
  - `mcComment_initComment`, `mcComment_addText`.
- Raw access
  - `mcComment_getContent`, `mcComment_getCommentCharStar`.
- Classification and retrieval
  - `mcComment_setProcedureComment`, `mcComment_getProcedureComment`, `mcComment_getAfterStatementComment`, `mcComment_getInbodyStatementComment`.
- Predicates
  - `mcComment_isProcedureComment`, `mcComment_isBodyComment`, `mcComment_isAfterComment`.

## Control flow

Expected usage from the header contract:

1. Create a descriptor when the lexer sees a comment start.
2. Append text chunks during scanning.
3. Optionally promote to a procedure comment when parser context identifies the relevant procedure name.
4. Query or consume the descriptor later according to whether it belongs to a procedure heading, body position, or trailing statement position.

The interface implies comments are semantic artifacts, not just raw tokens.

## Dependencies

- `GSYSTEM.h`
- `GDynamicStrings.h`
- `GnameKey.h`
- Standard generated support headers and `bool`.

## Integration points

- `GmcLexBuf.h` exposes comment descriptors as part of token buffering and comment side channels.
- Declaration builders in `Gdecl.h` can attach comments retrieved through this API to procedures and statements.

## Risks

- Since the type is opaque, callers must respect the consumption semantics of the implementation rather than assuming comments are freely reusable.
- The API separates classification from creation, so calling order matters for procedure comments.
- Raw `char *` access via `mcComment_getCommentCharStar` can tempt callers to treat the returned memory as mutable or long-lived without knowing ownership rules.

## Test/build signals

- Compile-time success confirms that lexer, parser, and declaration code agree on the opaque descriptor type.
- Link-time success depends on the implementation in `GmcComment.cc`.
- Integration tests should verify that comments survive lexing and are attached to the correct AST locations.
