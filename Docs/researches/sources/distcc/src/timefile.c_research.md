# Research: sources/distcc/src/timefile.c

## Purpose
Tracks host backoff timestamps by touching per-host files whose modification times encode the last failure moment.

## Important APIs/data structures
- `dcc_mark_timefile()` creates or updates the timestamp file for a host/lock namespace.
- `dcc_remove_timefile()` deletes the timestamp file.
- `dcc_check_timefile()` returns the current `st_mtime`, or zero if the file does not exist.

## Control flow
Each API first derives the filename through `dcc_make_lock_filename()`. Marking opens the lock file and writes one byte to ensure mtime changes. Removal tolerates `ENOENT`. Checking performs `stat()` and treats missing files as “no backoff record”.

## Dependencies
Uses lock-path helpers and lockfile open routines from neighboring lock modules, plus common logging and tempfile directory infrastructure.

## Integration points
This module supports host scheduling/backoff logic: callers can avoid reusing recently failed hosts until enough time has elapsed.

## Risks
The scheme is intentionally simple and coarse. It depends on filesystem mtimes, so clock behavior and timestamp granularity matter. File creation/removal races are tolerated only partially through `ENOENT` handling.

## Test/build signals
Expected signals are mtime changes after failed-host marking and zero/old timestamps affecting host retry behavior in scheduler code.
