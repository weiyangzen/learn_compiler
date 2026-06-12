# Research: sources/gcc/gcc/m2/pge-boot/GStrIO.cc

## Purpose
This file implements basic string-oriented console I/O on top of the generic `StdIO` character interface. It supports simple line editing while reading and newline emission while writing.

## Important APIs/Data Structures
The public surface is `StrIO_WriteLn`, `StrIO_ReadString`, and `StrIO_WriteString`. The only module-level state is the `IsATTY` flag, which controls whether typed characters are echoed during interactive input.

## Control Flow
`StrIO_ReadString` loops on `StdIO_Read`, handling delete/backspace, Ctrl-U (`ASCII_nak`), Ctrl-W (`ASCII_etb`), CR/LF termination, form feed, printable characters, and EOF as special cases. `WriteString` streams bytes until NUL, while `WriteLn` emits CR through `Echo` and always emits LF through `StdIO_Write`.

## Dependencies
The module depends on `GASCII.h`, `GStdIO.h`, and `Glibc.h`, plus `memcpy` for copying unbounded-array inputs. Although it includes `Glibc.h`, the current implementation does not call `isatty`; `_M2_StrIO_init` simply forces `IsATTY = false`.

## Integration Points
Because it sits on `StdIO`, this module automatically inherits any pushed input or output redirection handlers. It is the obvious text-line helper for higher bootstrap components that want terminal-like editing semantics.

## Risks
Echo is effectively disabled in this subset because `IsATTY` is never set true, so interactive behavior may differ from the comments. Buffer handling is manual and bounded by `_a_high`, and control-character handling is ASCII-specific.

## Test/Build Signals
Useful tests should cover editing commands, newline handling, EOF insertion, and long-line truncation. Build-wise, initialization order matters because `StdIO` must be ready before reads and writes make sense.
