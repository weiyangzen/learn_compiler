# Research: sources/cmake/Source/cm_fileno.cxx

## Purpose
Provides a tiny wrapper around the C runtime `fileno` function while arranging POSIX feature-test macros on platforms that require them.

## Important APIs/Data Structures
- `int cm_fileno(FILE* f)` is the only exported function.
- A conditional `_POSIX_C_SOURCE 200809L` definition is applied for some non-Windows, non-Solaris, non-OpenBSD builds.

## Control Flow
There is effectively no logic beyond calling `fileno(f)`. The interesting behavior is compile-time: the file ensures the right declaration is visible before including the header and calling the C library function.

## Dependencies
- Standard C `FILE*` and `fileno`.
- Platform preprocessor checks.

## Integration Points
This wrapper centralizes portability quirks for places in CMake that need a file descriptor from a `FILE*`.

## Risks
The usefulness is entirely platform-specific; if feature-test macro requirements change, this wrapper may need adjustment. It does not add null checking.

## Test/Build Signals
Build coverage across different Unix-like platforms is more important than runtime complexity here. A basic smoke test could compare `cm_fileno(stdout)` against direct runtime expectations.
