# Research: sources/cmake/Utilities/cmlibuv/src/unix/posix-hrtime.c

## Purpose
Supplies `uv__hrtime()` for Unix-like platforms that can use either `clock_gettime`, `mach_absolute_time`, or HP-UX `gethrtime`, with special bootstrap-only fallbacks for older environments.

## Important APIs/Data Structures
- `uv__hrtime(uv_clocktype_t type)` is the only exported symbol here.
- Compile-time branches select between Apple pre-10.12 bootstrap logic, HP-UX bootstrap logic, and the normal POSIX `CLOCK_MONOTONIC` implementation.
- On Apple, cached `mach_timebase_info_data_t` converts absolute hardware ticks into nanoseconds.

## Control Flow
- Apple bootstrap path lazily initializes timebase numerator/denominator and aborts if the Mach call fails.
- HP-UX bootstrap path directly returns `gethrtime()` output.
- Default path calls `clock_gettime(CLOCK_MONOTONIC, &t)` and converts `timespec` to nanoseconds, aborting on failure because a monotonic clock is treated as mandatory.

## Dependencies
- libuv headers for the function declaration.
- Platform clock APIs: `mach_absolute_time`, `mach_timebase_info`, `gethrtime`, `clock_gettime`.

## Integration Points
- Used by higher-level timing code such as loop metrics, condition timed waits, and any libuv code that needs monotonic nanosecond timestamps.
- The `CMAKE_BOOTSTRAP` guards indicate CMake vendors this file in environments where the full normal clock feature set may be unavailable.

## Risks
- The function aborts rather than returning an error, so clock failure is process-fatal.
- `type` is ignored in all branches, meaning callers cannot currently influence clock source precision/coarseness here.
- The Apple/HP-UX branches are explicitly bootstrap-only; accidental non-bootstrap use is blocked with preprocessor errors.

## Test/Build Signals
- Build signals are the strict preprocessor branches and `#error` checks that prevent unsupported reuse.
- Runtime correctness is easy to smoke-test through monotonicity and unit conversion, but there are no in-file assertions beyond fatal aborts.
- Successful compilation across Apple, HP-UX, and generic POSIX targets is itself a major part of this file's value.
