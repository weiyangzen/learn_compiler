# Research: sources/gcc/gcc/m2/mc/mcLexBuf.def

## Purpose
mcLexBuf.def provides a buffer for the all the tokens created by m2.lex. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `getProcedureComment`, `getBodyComment`, `getAfterComment`, `openSource`, `closeSource`, `reInitialize`, `resetForNewPass`, `getToken`, `insertToken`, `insertTokenAndRewind`.

## Control Flow
The lexer buffer API implies a staged token stream. Clients open or reset a source, repeatedly fetch tokens, optionally inject synthetic tokens, and query positional metadata or comment side channels between passes.

## Dependencies
Modula-2 imports tie it to `SYSTEM: ADDRESS`, `mcReserved: toktype`, `DynamicStrings: String`, `mcComment: commentDesc`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/GmcLexBuf.h`.

## Integration Points
It sits on the lexical front end boundary, where tokens, comments, and source positions are captured before later semantic passes. It exposes contracts that parser-state and AST-building modules use to preserve token semantics and comment metadata across passes.

## Risks
Lexer buffering must preserve token order, inserted-token semantics, and line metadata across passes; off-by-one bugs here would cascade broadly.

## Test/Build Signals
There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface.
