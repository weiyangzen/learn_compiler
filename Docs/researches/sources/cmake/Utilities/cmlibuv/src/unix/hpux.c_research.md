# Research: sources/cmake/Utilities/cmlibuv/src/unix/hpux.c

## Purpose
Provides the HP-UX high-resolution clock implementation used by the Unix core time helpers.

## Important APIs/data structures
- Single exported helper: `uv__hrtime(uv_clocktype_t type)`.
- Uses `uv_clocktype_t` from `internal.h`, though the `type` parameter is ignored here.

## Control flow
- `uv__hrtime` simply returns `gethrtime()` cast to `uint64_t`.
- No branching, state, or loop interaction exists in this file.

## Dependencies
- HP-UX time interface `gethrtime()`.
- `uv.h` and `internal.h` for the shared prototype and clock type definition.

## Integration points
- Called by generic Unix loop/time code, notably `uv__update_time` in `internal.h`, so this file acts as the platform-specific backend for event loop timekeeping on HP-UX.

## Risks
- Ignores the `UV_CLOCK_PRECISE` vs `UV_CLOCK_FAST` distinction, so there is no platform-specific optimization choice here.
- Correctness depends entirely on HP-UX `gethrtime()` semantics and units matching libuv's nanosecond expectation.

## Test/build signals
- Build signal is minimal: the file exists solely to satisfy HP-UX linkage for `uv__hrtime`.
- Tests should confirm monotonic increasing values and that loop time updates built on top of this function behave correctly.
