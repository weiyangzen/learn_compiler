# Research: sources/gcc/libgcc/config/gthr-rtems.h

## Purpose
Maps the GCC gthread API onto RTEMS pthread, scheduler, mutex, recursive-mutex, and condition primitives. The file is the inline adapter layer used by libgcc and libstdc++ on RTEMS.

## Important APIs/Data Structures
- Typedefs map GCC thread abstractions onto RTEMS/POSIX types.
- Inline wrappers forward create/join/TLS operations to pthread APIs and lock/condition operations to RTEMS control primitives.
- `__gthread_active_p` always returns `1`.

## Control Flow
Each wrapper is a thin adapter that forwards to the RTEMS API and, in some cases, normalizes the return shape expected by GCC runtime code.

## Dependencies
Depends on RTEMS internal lock headers, pthread headers, and scheduler support.

## Integration Points
This is the thread backend selected by `gthr.h` on RTEMS and is consumed by libstdc++ synchronization code.

## Risks
The backend is tightly coupled to RTEMS internal structures, so API churn there can subtly affect GCC runtime semantics.

## Test/Build Signals
Build signal is successful inclusion of RTEMS lock internals and condition support. Runtime signal is basic thread/mutex/condition smoke testing on RTEMS.
