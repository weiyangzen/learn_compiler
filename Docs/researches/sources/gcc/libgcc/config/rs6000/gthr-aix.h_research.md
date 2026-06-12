# Research: sources/gcc/libgcc/config/rs6000/gthr-aix.h

## Purpose
Selects the thread implementation header used by libgcc/libobjc on AIX.

## Important APIs/data structures
- Includes `gthr-posix.h` when `_THREAD_SAFE` is defined, otherwise `gthr-single.h`.

## Control flow
- No runtime logic; the header is a compile-time switch.

## Dependencies
- Depends on the presence of the chosen generic gthr headers.

## Integration points
- Controls whether AIX libgcc code is built with thread-aware or single-thread stubs.

## Risks
- Misdefinition of `_THREAD_SAFE` would choose the wrong threading model for the whole build.

## Test/build signals
- Build matrix should cover both threaded and non-threaded AIX configurations.

