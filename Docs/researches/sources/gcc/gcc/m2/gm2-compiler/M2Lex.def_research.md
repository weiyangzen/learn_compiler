# Research: sources/gcc/gcc/m2/gm2-compiler/M2Lex.def

## Purpose
This module exposes a non-tokenized lexical analyzer interface that works directly with textual Modula-2 symbols.

## Important APIs/Data Structures
The public data consists of `MaxLine` and the mutable buffers `CurrentSymbol` and `LastSymbol`, both fixed-size `ARRAY [0..MaxLine] OF CHAR`. The API covers source lifecycle (`OpenSource`, `CloseSource`), lookahead and matching (`GetSymbol`, `SymIs`, `IsSym`, `PutSymbol`), and direct textual error reporting (`WriteError`).

## Control Flow
Callers open a source, repeatedly call `GetSymbol` to update `CurrentSymbol`, optionally use `SymIs` for consuming match tests or `IsSym` for non-consuming checks, and can push one symbol back with `PutSymbol`. Errors are reported against the current lexical position via `WriteError`.

## Dependencies
There are no explicit imports.

## Integration Points
This interface appears suited to older or simpler textual parsing paths where token enums are unnecessary. It is separate from `M2LexBuf`, which handles fully tokenized buffered lexing.

## Risks
The API relies on fixed-size character arrays and mutable global buffers, which makes truncation and reentrancy concerns likely. `PutSymbol` also implies only limited pushback semantics.

## Test/Build Signals
Useful signals are correct maintenance of `CurrentSymbol` and `LastSymbol`, correct consuming/non-consuming match behavior, and usable source-pointing errors. Build regressions are low risk because the interface is self-contained.
