# Research: sources/gcc/gcc/m2/mc-boot/GStrIO.cc

## Purpose
`GStrIO.cc` provides simple line-oriented string input and output on top of the generic character I/O stack.

## Important APIs/Data Structures
It exports `StrIO_WriteLn`, `StrIO_ReadString`, and `StrIO_WriteString`. Internal helpers are `Erase`, `Echo`, and `AlphaNum`, and there is one module-global flag, `IsATTY`.

## Control Flow
`StrIO_WriteLn` emits CR through `Echo` and LF through `StdIO_Write`. `StrIO_ReadString` loops character-by-character using `StdIO_Read`, handling delete/backspace, Ctrl-U (`ASCII_nak`), Ctrl-W (`ASCII_etb`), form feed, printable characters, and EOF. Editing feedback goes through `Echo`, which only writes when `IsATTY` is true. `StrIO_WriteString` walks the nul-terminated input buffer and forwards each character to `StdIO_Write`. The module init currently forces `IsATTY = false`.

## Dependencies
The implementation depends on `GASCII`, `GStdIO`, and `Glibc`.

## Integration Points
`GNumberIO.cc` relies on this file for all interactive numeric reading and formatted string output. `GPushBackInput.cc` also uses `StrIO_WriteString` and `WriteLn` for diagnostics.

## Risks
Interactive editing behavior is effectively disabled because `_M2_StrIO_init` hardcodes `IsATTY` to false instead of probing the terminal. Input beyond the destination bound is only partially handled, with bell output but no richer error reporting. The implementation is byte-oriented and not multibyte aware.

## Test/Build Signals
The generated init/fini hooks are present. Valuable tests include control-character editing, EOF behavior, truncation at buffer limits, and confirming that non-interactive mode suppresses echo.
