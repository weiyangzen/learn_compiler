# Research: sources/gcc/gcc/m2/mc-boot/GmcComment.cc

## Purpose

`GmcComment.cc` implements comment capture and classification for the Modula-2 frontend. It stores comment text, classifies comments as procedure-heading, in-body, or after-statement comments, and ensures each comment is consumed at most once when later attached to declarations or statements.

## Important APIs/data structures

- `enum mcComment_commentType`
  - `mcComment_unknown`, `mcComment_procedureHeading`, `mcComment_inBody`, `mcComment_afterStatement`.
- `struct mcComment__T1_r`
  - Holds `type`, `content`, `procName`, and a `used` flag.
- Public APIs
  - `mcComment_initComment`, `mcComment_addText`, `mcComment_getContent`, `mcComment_getCommentCharStar`, `mcComment_setProcedureComment`, `mcComment_getProcedureComment`, `mcComment_getAfterStatementComment`, `mcComment_getInbodyStatementComment`, `mcComment_isProcedureComment`, `mcComment_isBodyComment`, `mcComment_isAfterComment`.
- Internal helpers
  - `RemoveNewlines` trims leading newlines/whitespace.
  - `seenProcedure` checks whether the procedure name is the first significant word in a comment.

## Control flow

1. The lexer starts a comment with `mcComment_initComment`, classifying it provisionally as in-body or after-statement based on whether only spaces preceded it on the line.
2. Comment text fragments are appended with `mcComment_addText`.
3. Parser or lexer logic can call `mcComment_setProcedureComment` to promote a comment to procedure-heading when the first word matches a procedure name.
4. Later consumers retrieve a comment via `mcComment_getProcedureComment`, `mcComment_getAfterStatementComment`, or `mcComment_getInbodyStatementComment`.
5. Retrieval marks the descriptor as `used`, preventing the same comment from being attached multiple times.

The implementation preserves the full text in a `DynamicStrings_String` and only classifies by metadata rather than altering the content.

## Dependencies

- `GDynamicStrings.h`
  - Stores and concatenates comment content.
- `GnameKey.h`
  - Procedure-name matching uses interned symbol names.
- `GmcDebug.h`
  - Allocation assertions.
- `GASCII.h`
  - Newline constant handling.
- `Glibc.h`
  - Used by the debugging dump helper.
- `GStorage.h`
  - Allocation of descriptors.

## Integration points

- `GmcLexBuf.cc` stores `mcComment_commentDesc` on comment tokens and exposes procedure/body/after comment accessors built on this module.
- `Gdecl.h` exports many comment-attachment functions that likely consume these descriptors or derived strings.
- Procedure parsing uses `mcComment_setProcedureComment` to attach heading comments to declarations.

## Risks

- Comment descriptors are mutable and single-consumption; retrieving a comment from the wrong phase can hide it from the intended consumer.
- `setProcedureComment` relies on prefix matching of the first word after trimming newlines, which may misclassify unusual formatting.
- There is no visible destructor API for comment descriptors here, so lifetime depends on the wider runtime or GC-style string management.

## Test/build signals

- Runtime tests should cover procedure-heading recognition, preservation of multiline text, whitespace trimming, and one-shot retrieval behavior.
- Integration with lexer tests is important because classification depends on how `onlySpaces` is computed upstream.
- The generated module init/fini hooks are no-ops, indicating no global state is required beyond per-comment descriptors.
