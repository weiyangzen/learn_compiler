# Research: sources/gcc/gcc/m2/pge-boot/GPushBackInput.cc

## Purpose
This file implements a simple pushback input stack over `FIO_File`, with line tracking, optional debug echoing, and parser-oriented diagnostic helpers.

## Important APIs/data structures
- Fixed-size global arrays `FileName` and `CharStack` store the current filename and pushback buffer.
- Global counters `ExitStatus`, `Column`, `StackPtr`, and `LineNo` track warning state and input position.
- `MaxPushBackStack` and `MaxFileName` are compile-time bounds.
- `ErrChar` is a small adapter that routes `StdIO` output to stderr.

## Control flow
- `Init` resets warning state, stack depth, and position counters.
- `Open` copies the filename into global storage, resets state, and returns a readable `FIO_File`.
- `GetCh` first drains the pushback stack if present; otherwise it reads from the file, skips carriage returns, updates line/column counters, optionally echoes the character in debug mode, and returns NUL at EOF or file error.
- `PutCh`, `PutString`, and `PutStr` push characters back in reverse order so that later `GetCh` returns them in original order.
- `Error` emits `filename:line:message` to stderr and exits immediately; warning routines emit similar diagnostics but only set `ExitStatus = 1`.

## Dependencies
- `GFIO.h`, `GDynamicStrings.h`, and `GASCII.h`
- `GDebug.h` for overflow/assert failure halts
- `GStrLib.h`, `GNumberIO.h`, `GStrIO.h`, `GStdIO.h`
- `Glibc.h`

## Integration points
- Scanner/parser code can use this as its only character source and lookahead mechanism.
- Tool drivers can consult `GetExitStatus` after a parse pass to decide final success or warning exit code.
- `StdIO_PushOutput`/`PopOutput` are used to redirect formatted diagnostics to stderr temporarily.

## Risks
- Column tracking is only updated on file reads, not on `PutCh`; `GetColumnPosition` compensates with `Column - StackPtr`, which is approximate and can underflow to zero for deep pushback.
- `Error` closes `FIO_StdErr` before exiting, which is unusual and could surprise later cleanup code.
- Pushback depth is capped at 8192 and overflow is fatal.
- Line numbers only increment on LF after CR filtering, so unusual newline encodings may be handled imperfectly.

## Test/build signals
- The fixed-size pushback stack and filename buffer are the main structural limits worth stressing.
- Because debug mode echoes every consumed character, tests can use it to observe scanner behavior without instrumenting callers.
- The bootstrap-generated style indicates that parser-facing semantics are inherited from `PushBackInput.mod`; behavior mismatches should be traced there.
