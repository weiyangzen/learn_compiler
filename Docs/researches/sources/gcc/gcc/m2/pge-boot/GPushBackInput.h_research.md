# Research: sources/gcc/gcc/m2/pge-boot/GPushBackInput.h

## Purpose
This header defines a pushback-capable character input interface for the bootstrap runtime. It wraps file reading with a LIFO character stack and exposes line/column-aware error reporting helpers.

## Important APIs/data structures
- `PushBackInput_Open` and `Close` manage the underlying `FIO_File`.
- `GetCh` reads from either the pushback stack or the file.
- `PutCh`, `PutString`, and `PutStr` push characters or strings back for later consumption.
- `Error`, `WarnError`, and `WarnString` emit diagnostics associated with the current file and line.
- `GetExitStatus`, `SetDebug`, `GetColumnPosition`, and `GetCurrentLine` expose parser-support state.

## Control flow
The intended use is scanner-style: open a file, read characters with `GetCh`, push back lookahead when needed, and report diagnostics using the tracked filename and line/column state.

## Dependencies
- `GFIO.h`
- `GDynamicStrings.h`

## Integration points
- Parsers and scanners can use the pushback stack for tokenization lookahead.
- Warning accumulation through `GetExitStatus` lets a caller decide final process exit code after non-fatal parse issues.

## Risks
- The interface documents column tracking but does not describe how putback interacts with line and column position.
- The pushback stack has a fixed maximum depth, so large macro or include expansion workloads could overflow it if not managed carefully.

## Test/build signals
- This is a parser-adjacent utility, so tests should cover newline handling, pushback order, and warning/error formatting.
- The presence of both `WarnError` and `WarnString` suggests tests should exercise single-line and multi-line diagnostic paths.
