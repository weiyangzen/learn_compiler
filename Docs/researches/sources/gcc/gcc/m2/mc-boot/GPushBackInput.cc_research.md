# Research: sources/gcc/gcc/m2/mc-boot/GPushBackInput.cc

## Purpose
`GPushBackInput.cc` implements a scanner-oriented input source that can read from a file while also supporting character and string pushback, tracked file/line metadata, and warning/error reporting.

## Important APIs/Data Structures
The module exports `PushBackInput_Open`, `GetCh`, `PutCh`, `PutString`, `PutStr`, `Error`, `WarnError`, `WarnString`, `Close`, `GetExitStatus`, `SetDebug`, `GetColumnPosition`, and `GetCurrentLine`. Core state is global: `FileName`, `CharStack`, `ExitStatus`, `Column`, `StackPtr`, `LineNo`, and `Debugging`. The pushback stack capacity is fixed by `MaxPushBackStack`.

## Control Flow
`Open` resets state, remembers the file name, and opens an `FIO_File`. `GetCh` first drains the pushback stack; otherwise it reads from the file, skips carriage returns, updates line/column counters, and optionally echoes in debug mode. `PutString` and `PutStr` push content in reverse order so later `GetCh` returns it in forward order. `Error` and `WarnError` temporarily redirect `StdIO` output to stderr, print `file:line:message`, and then either exit or set `ExitStatus`. `WarnString` streams a dynamic string with per-line prefixes.

## Dependencies
The implementation depends on `GFIO`, `GDynamicStrings`, `GASCII`, `GDebug`, `GStrLib`, `GNumberIO`, `GStrIO`, `GStdIO`, and `Glibc`.

## Integration Points
This module fits tokenizers and source readers that need one-character lookahead or backtracking. Its diagnostic helpers tie directly into the runtime string and number I/O layers.

## Risks
All state is global, so the module is not reentrant and cannot track multiple open files independently. The pushback stack hard-fails via `Debug_Halt` when capacity is exceeded. `WarnString` writes through the current `StdIO` output path instead of explicitly forcing stderr, unlike `WarnError`. Column tracking is approximate once characters are pushed back.

## Test/Build Signals
The init hook disables debugging and resets counters. Useful validation points are CR/LF handling, line/column accounting after pushback, warning exit-status behavior, and stack-overflow protection.
