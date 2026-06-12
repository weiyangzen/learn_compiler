# Research: sources/distcc/src/timefile.h

## Purpose
Declares the timefile API used to mark, clear, and inspect per-host backoff timestamps.

## Important APIs/data structures
- `dcc_mark_timefile()`
- `dcc_remove_timefile()`
- `dcc_check_timefile()`

Each function takes a lock-name namespace and a `dcc_hostdef` pointer, with `dcc_check_timefile()` additionally returning a `time_t`.

## Control flow
There is no runtime logic here; the header defines a tiny contract for callers that manage failure timestamps.

## Dependencies
Requires `time_t` and `struct dcc_hostdef` visibility at include sites.

## Integration points
Consumed by host scheduling and lock/backoff code, with implementation in `timefile.c`.

## Risks
Because the API is file-based and host-structure-based, callers must provide stable host identity and consistent lock namespaces or the backoff records become fragmented.

## Test/build signals
Compile/link success against `timefile.c` and scheduler behavior that honors recorded mtimes are the relevant signals.
