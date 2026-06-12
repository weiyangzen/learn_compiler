# Research: sources/gcc/gcc/m2/gm2-compiler/M2LexBuf.def

## Purpose
This module exposes the buffered token stream used by the main gm2 lexer, including token metadata, rewinding, virtual-token synthesis, and include-aware source mapping.

## Important APIs/Data Structures
The public constants `UnknownTokenNo` and `BuiltinTokenNo` define sentinel token identities. Public lexer state is exposed through `currenttoken`, `currentstring`, `currentcolumn`, and `currentinteger`. The API covers source lifecycle, pass reset, token consumption/insertion, previous/current token metadata, token-name lookup, line/column/file/location mapping, virtual-token creation (`MakeVirtualTok`, `MakeVirtual2Tok`), lexer-producer hooks (`AddTok*`, `SetFile`, `PushFile`, `PopFile`), and debugging helpers (`PrintTokenNo`, `DisplayToken`, `DumpTokens`).

## Control Flow
The lexer implementation populates the buffer via the `AddTok*` procedures and file-stack hooks. Compiler passes consume tokens through `GetToken`, can insert or rewind tokens for grammar recovery or synthesized constructs, and may reset the stream for a new pass without rebuilding the underlying token store.

## Dependencies
It depends on `SYSTEM.ADDRESS`, `M2Reserved.toktype`, `DynamicStrings.String`, GCC `location_t`, and `NameKey.Name`.

## Integration Points
This module is the central token/source-position service for the gm2 frontend. Diagnostic code, parsers, include handling, and any pass that needs stable token numbering all depend on it.

## Risks
The interface is heavily stateful and exposes mutable globals. Virtual-token synthesis, include-depth mapping, and rewind behavior are particularly sensitive because they affect diagnostics and semantic attribution even when parsing succeeds.

## Test/Build Signals
Strong signals are stable token numbering across passes, correct token-to-line/column/location mapping through include stacks, and correct behavior of inserted and virtual tokens. GCC-integrated builds also depend on `TokenToLocation` staying aligned with `location_t` expectations.
