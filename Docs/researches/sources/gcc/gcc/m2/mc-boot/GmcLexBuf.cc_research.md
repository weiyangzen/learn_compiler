# Research: sources/gcc/gcc/m2/mc-boot/GmcLexBuf.cc

## Purpose

`GmcLexBuf.cc` implements the shared token buffer for the bootstrap Modula-2 lexer/parser pipeline. It captures the token stream emitted by `mcflex`, preserves source-file/include provenance for each token, tracks attached comments, and lets later passes replay or splice the token stream without rescanning the source files.

## Important APIs/data structures

- `struct mcLexBuf_tokenDesc_r`
  - Per-token record: token kind, interned string, integer value, comment descriptor, line, column, and source-file stack snapshot.
- `struct mcLexBuf__T2_r`
  - Token bucket with `buf[MaxBucketSize+1]`, `len`, and `next`.
- `struct mcLexBuf__T1_r`
  - Doubly-linked circular source/include stack node carrying filename plus line/column of include transitions.
- Global lexer-facing state
  - `mcLexBuf_currenttoken`, `mcLexBuf_currentstring`, `mcLexBuf_currentcolumn`, `mcLexBuf_currentinteger`, `mcLexBuf_lastcomment`, `mcLexBuf_currentcomment`.
- Global buffer state
  - `procedureComment`, `bodyComment`, `afterComment`, `currentSource`, `useBufferedTokens`, `currentUsed`, `listOfTokens`, `nextTokNo`.
- Public APIs
  - Source lifecycle: `mcLexBuf_openSource`, `mcLexBuf_closeSource`, `mcLexBuf_reInitialize`, `mcLexBuf_resetForNewPass`.
  - Token movement: `mcLexBuf_getToken`, `mcLexBuf_insertToken`, `mcLexBuf_insertTokenAndRewind`.
  - Position lookup: `mcLexBuf_getPreviousTokenLineNo`, `mcLexBuf_getLineNo`, `mcLexBuf_getTokenNo`, `mcLexBuf_tokenToLineNo`, `mcLexBuf_getColumnNo`, `mcLexBuf_tokenToColumnNo`, `mcLexBuf_findFileNameFromToken`, `mcLexBuf_getFileName`.
  - Token construction from lexer callbacks: `mcLexBuf_addTok`, `mcLexBuf_addTokCharStar`, `mcLexBuf_addTokInteger`, `mcLexBuf_addTokComment`, `mcLexBuf_setFile`, `mcLexBuf_pushFile`, `mcLexBuf_popFile`.
  - Comment side channels: `mcLexBuf_getProcedureComment`, `mcLexBuf_getBodyComment`, `mcLexBuf_getAfterComment`.

## Control flow

1. Initialization
   - `_M2_mcLexBuf_init` resets all token and source-list state.
2. Initial scanning pass
   - `mcLexBuf_openSource` opens the source through `mcflex`, sets the current file, synchronizes buffer offsets, and reads the first token.
   - `mcflex_getToken` drives token production, while the lexer calls `mcLexBuf_addTok*` and file-push/pop hooks to append tokens and include-stack snapshots.
3. Buffer storage
   - Tokens are appended into fixed-size buckets via `addTokToList`.
   - Every token stores its source-list snapshot, enabling later file/line reconstruction.
4. Replay passes
   - `mcLexBuf_resetForNewPass` flips `useBufferedTokens` and rewinds `nextTokNo` to zero.
   - Later `mcLexBuf_getToken` calls read directly from buffered buckets rather than from `mcflex`.
5. Comment handling
   - Comment tokens are skipped from the consumer-visible token stream but update `procedureComment`, `bodyComment`, or `afterComment`.
   - `mcLexBuf_getAfterComment` may peep ahead on the current line to capture trailing comments before control constructs consume them.
6. Editing/splicing
   - `insertToken` and `insertTokenAndRewind` modify the buffered stream around the current token for later-pass parser needs.

## Dependencies

- `Gmcflex.h`
  - Actual lexer/token producer.
- `GmcReserved.h`
  - Token enumeration.
- `GmcComment.h`
  - Comment classification and descriptors.
- `GDynamicStrings.h`, `GnameKey.h`, `GFormatStrings.h`
  - Token text interning and integer formatting.
- `GmcPrintf.h`, `GmcDebug.h`, `GM2RTS.h`, `GStorage.h`, `Glibc.h`
  - Debugging, fatal halts, allocation, and string-length checks.

## Integration points

- `GmcComp.cc` depends on this buffer to support repeated parser passes over the same token stream.
- `GmcError.cc` uses token-to-file/line/column and include-depth lookups to print diagnostics.
- The lexer calls the `addTok*` and file stack APIs while scanning preprocessed input.
- Comment attachment in declaration/statement construction starts from the side-channel comment getters here.

## Risks

- The module is deeply stateful and non-reentrant; one process-wide token stream is assumed.
- Source/include provenance relies on copying or duplicating `currentSource` at the right times; mistakes there would corrupt diagnostics for nested includes.
- `insertToken*` mutates buffered tokens in place, which is powerful but fragile if later passes assume immutability.
- `popFile` has only a comment placeholder for mismatched file-name cases, so some preprocessing inconsistencies may be silently tolerated.
- `addTokCharStar` contains a debug-only-looking length check that calls an empty `stop()` helper when strings exceed 80 characters; that suggests leftover instrumentation rather than real enforcement.

## Test/build signals

- Multi-pass compilation is the key integration signal: the initial scan and buffered replay must produce identical parser-visible token sequences.
- Diagnostics tests across included files validate `findFileNameFromToken`, line/column lookups, and source-stack snapshots.
- Lexer tests should verify comment skipping, procedure/body/after comment side channels, and token insertion behavior.
