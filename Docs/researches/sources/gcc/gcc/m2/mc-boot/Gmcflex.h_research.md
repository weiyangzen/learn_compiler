# Research: sources/gcc/gcc/m2/mc-boot/Gmcflex.h

## Purpose
`Gmcflex.h` declares the interface between mc and its flex-generated lexer. It gives the rest of the compiler a small opaque API to open a source stream, fetch tokens, query position, and report lexer-local errors.

## Important APIs/Data Structures
- Source lifecycle: `mcflex_openSource(void *s)` and `mcflex_closeSource()`.
- Token stream access: `mcflex_getToken()`.
- Position queries: `mcflex_getLineNo()`, `mcflex_getColumnNo()`, and `mcflex_getTotalLines()`.
- Diagnostic hook: `mcflex_mcError(void *s)`.
- The interface is intentionally opaque, using `void *` for both source and token/error payloads.

## Control Flow
This header contains declarations only. Expected use is: open a source object, repeatedly call `getToken`, consult line/column metadata as needed, and finally close the source.

## Dependencies
It includes `GSYSTEM.h` and the generated support scaffolding but no token-specific types; those remain in separate lexer/parser contracts such as `GmcReserved.h`.

## Integration Points
This is the entry point from preprocessing/file handling into lexing. Parser and diagnostic layers depend on the position APIs, while front-end setup code must supply whatever source object shape `openSource` expects.

## Risks
The pervasive use of `void *` hides ownership and type expectations, so misuse cannot be caught at compile time. The header also does not specify whether returned token pointers remain valid across subsequent lexer calls, which matters for consumers storing tokens.

## Test/Build Signals
Because only declarations are present, validation comes from successful linkage against the lexer implementation and from end-to-end tokenization tests that confirm line/column tracking and error reporting.
