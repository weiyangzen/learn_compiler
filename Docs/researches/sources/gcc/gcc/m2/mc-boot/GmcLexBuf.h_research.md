# Research: sources/gcc/gcc/m2/mc-boot/GmcLexBuf.h

## Purpose

`GmcLexBuf.h` exposes the shared lexical token-buffer interface used by the bootstrap compiler. It combines visible current-token globals with APIs for opening source files, replaying or modifying the buffered token stream, mapping tokens back to source coordinates, and retrieving classified comments.

## Important APIs/data structures

- Current-token globals
  - `mcLexBuf_currenttoken`
  - `mcLexBuf_currentstring`
  - `mcLexBuf_currentcolumn`
  - `mcLexBuf_currentinteger`
  - `mcLexBuf_lastcomment`
  - `mcLexBuf_currentcomment`
- Comment accessors
  - `mcLexBuf_getProcedureComment`, `mcLexBuf_getBodyComment`, `mcLexBuf_getAfterComment`.
- Source/token lifecycle
  - `mcLexBuf_openSource`, `mcLexBuf_closeSource`, `mcLexBuf_reInitialize`, `mcLexBuf_resetForNewPass`, `mcLexBuf_getToken`.
- Stream editing
  - `mcLexBuf_insertToken`, `mcLexBuf_insertTokenAndRewind`.
- Source mapping
  - `mcLexBuf_getPreviousTokenLineNo`, `mcLexBuf_getLineNo`, `mcLexBuf_getTokenNo`, `mcLexBuf_tokenToLineNo`, `mcLexBuf_getColumnNo`, `mcLexBuf_tokenToColumnNo`, `mcLexBuf_findFileNameFromToken`, `mcLexBuf_getFileName`.
- Lexer callback surface
  - `mcLexBuf_addTok`, `mcLexBuf_addTokCharStar`, `mcLexBuf_addTokInteger`, `mcLexBuf_addTokComment`, `mcLexBuf_setFile`, `mcLexBuf_pushFile`, `mcLexBuf_popFile`.

## Control flow

This header supports both consumers and producers of lexical data:

1. The lexer side calls `addTok*` and file-stack methods while scanning.
2. Parser/pass code opens the source, advances with `getToken`, and consults the current-token globals.
3. Later passes can rewind via `resetForNewPass` and replay buffered tokens.
4. Diagnostics and AST code use the mapping and comment APIs to relate tokens back to source context.

## Dependencies

- `GSYSTEM.h`
- `GmcReserved.h`
- `GDynamicStrings.h`
- `GmcComment.h`
- Standard generated support headers and `bool`.

## Integration points

- Central dependency for generated parsers, compiler driver code, and diagnostics.
- Bridges the lexer implementation to comment handling and source mapping.
- The global variables make it look lexer-like to generated parser code while the functions preserve multi-pass buffering under the hood.

## Risks

- The presence of mutable global current-token state means callers must observe strict sequencing; the API is not thread-safe or reentrant.
- The dual producer/consumer nature of the interface makes misuse possible if parser code accidentally calls producer-side helpers.
- Stream-editing APIs can subtly change parser behavior across passes.

## Test/build signals

- Compile-time success confirms agreement among token enums, dynamic strings, and comment descriptors.
- Link-time success requires the substantial implementation in `GmcLexBuf.cc`.
- End-to-end parser and diagnostics tests are the meaningful runtime signals for this contract.
