# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/debug.c

## Purpose
Implements trace logging for the PDCurses codebase. It manages the `trace` file, optional per-write flushing, and the `PDC_debug()` sink used by the `PDC_LOG()` macro throughout the listed sources.

## Important APIs/Data Structures
Public APIs are `traceon()`, `traceoff()`, and `PDC_debug()`. State lives in `SP->dbfp` and the file-local `want_fflush` flag.

## Control Flow
`traceon()` closes any existing debug stream, opens `trace` in append mode, optionally enables flush-on-write from `PDC_TRACE_FLUSH`, and logs its own activation. `PDC_debug()` returns immediately if there is no live screen or debug file; otherwise it prepends clock and wall-clock timestamps and writes the formatted message. `traceoff()` logs shutdown, closes the file, clears `SP->dbfp`, and resets flush behavior.

## Dependencies
Depends on `SP`, standard stdio/varargs/time routines, and the global logging macro usage pattern established elsewhere. The implementation assumes a single active `SCREEN`.

## Integration Points
Every source file that calls `PDC_LOG()` routes through this module, so failures here reduce observability across the subsystem. The environment-controlled flush mode is aimed at crash diagnostics and interacts with any external reproduction harness that reads `trace`.

## Risks
Logging is global to the active `SCREEN`; multi-screen behavior is not supported. `traceon()` writes to a fixed filename in the current working directory, which can collide across runs or fail in read-only contexts. The file only calls `fflush()`, not an OS-level sync, so hard crashes can still lose trailing log data.

## Test/Build Signals
This file is instrumentation-oriented and has no local assertions. Regression checks should verify that `traceon()` reopens cleanly, `PDC_debug()` becomes a no-op without `SP->dbfp`, and `PDC_TRACE_FLUSH` changes flush behavior without altering message formatting.
