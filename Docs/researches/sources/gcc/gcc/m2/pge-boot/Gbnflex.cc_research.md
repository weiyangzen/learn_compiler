# Research: sources/gcc/gcc/m2/pge-boot/Gbnflex.cc

## Purpose
This file implements a simple lexer for the `pg`/BNF bootstrap tooling. It tokenizes source text using a pushback input stream, a reserved-word symbol table, and a small amount of quote/comment state.

## Important APIs/Data Structures
Core globals are the input file handle `f`, reserved-word tree `ReservedWords`, current token name `CurrentToken`, current token type `CurrentType`, `Debugging`, `InQuote`, and `QuoteChar`. Public APIs cover source open/close, character get/put, token inspection and consumption, whitespace/comment skipping, token pushback, reserved-word checks, and debug mode.

## Control Flow
`Init` seeds the reserved-word tree with punctuation and keyword tokens. `bnflex_AdvanceToken` is the main state machine: it either continues quote handling or skips comments/whitespace, then scans punctuation, quoted content, or generic text into a fixed buffer, interns it with `NameKey_MakeKey`, and classifies it via the reserved-word tree; if debug is enabled it prints the token through `WriteToken`.

## Dependencies
The implementation depends on `GPushBackInput`, `GSymbolKey`, `GASCII`, `GDebug`, `GNameKey`, `GStrLib`, `GFIO`, `GStrCase`, and `GStdIO`. It therefore sits on several lower-level text, symbol, and I/O utilities from the bootstrap runtime.

## Integration Points
This module is the clearest consumer of `SymbolKey`, using it as a token-kind lookup table keyed by `NameKey`. Parser-style code can drive it through `SymIs`, `IsSym`, and `GetCurrentTokenType` without touching raw characters.

## Risks
Token scanning is manual and buffer-bounded by `MaxNameLength`, so long tokens can truncate silently. Quote handling is stateful and emits warnings for missing terminators, comment recognition is hard-coded to `--`, and repeated calls to `bnflex_GetChar` through the pushback interface make the logic dense and easy to misread.

## Test/Build Signals
Important tests include reserved-word classification, quoted literals, unterminated quotes, comment skipping, token pushback, and EOF behavior. Initialization also matters because the reserved-word tree must be populated before lexing starts.
