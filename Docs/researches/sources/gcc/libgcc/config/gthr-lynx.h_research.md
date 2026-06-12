# Research: sources/gcc/libgcc/config/gthr-lynx.h

## Purpose
Selects the LynxOS gthread backend, using POSIX threads in multithreaded builds and the single-thread stub backend otherwise. It also disables weak pthread assumptions that are unsafe with static LynxOS libc linkage.

## Important APIs/Data Structures
- `_MULTITHREADED` selects `gthr-posix.h` versus `gthr-single.h`.
- `pthread_setspecific` is forced to use the function form rather than a problematic macro form.
- `GTHREAD_USE_WEAK` is set to `0` for the threaded case.

## Control Flow
The header checks the multithreaded build mode, patches LynxOS-specific pthread issues, and then includes the appropriate generic GCC thread backend header.

## Dependencies
Depends on LynxOS pthread headers plus GCC's generic gthread backends.

## Integration Points
It is the target-selection shim seen by libgcc, libstdc++, and libobjc on LynxOS.

## Risks
If LynxOS header behavior changes, the macro undef and forced non-weak policy can become stale or insufficient.

## Test/Build Signals
Build signal is clean threaded and non-threaded multilib compilation without weak pthread misuse. Runtime signal is avoiding null pthread entry points in static multithreaded links.
