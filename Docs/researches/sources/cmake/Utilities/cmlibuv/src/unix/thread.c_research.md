# Research: sources/cmake/Utilities/cmlibuv/src/unix/thread.c

## Purpose
Implements libuv's Unix threading and synchronization primitives over pthreads and platform-specific semaphore/name APIs.

## Important APIs/Data Structures
- Thread APIs: `uv_thread_create`, `uv_thread_create_ex`, `uv_thread_join`, `uv_thread_detach`, affinity helpers, CPU query, and thread name get/set wrappers.
- Synchronization APIs: mutexes, rwlocks, once, semaphores, condition variables, and thread-local storage keys.
- Internal helpers handle minimum/default stack sizing, glibc semaphore compatibility, and per-platform thread-name routines.
- Custom semaphore fallback uses `uv_semaphore_t` containing `uv_mutex_t`, `uv_cond_t`, and a counter.

## Control Flow
- Thread creation computes a stack size from explicit options or platform defaults, rounds to page boundaries, initializes `pthread_attr_t` when needed, and then spawns the thread.
- Affinity helpers translate libuv byte masks into native CPU sets and use pthread or sched affinity APIs where supported.
- Semaphore initialization chooses among Mach semaphores on Apple, native POSIX semaphores, or a custom mutex/cond-based fallback for old glibc and z/OS.
- Condition variables use `CLOCK_MONOTONIC` where available, with platform-specific timed-wait implementations on Apple and z/OS.
- Thread naming is split by platform because pthread naming APIs vary widely in signature and availability.

## Dependencies
- Pthreads, POSIX semaphores, Mach semaphores on macOS, CPU affinity APIs on Linux/FreeBSD, glibc version reporting when available.
- `uv__hrtime()` for monotonic timed waits on most non-Apple/non-z/OS platforms.

## Integration Points
- Used throughout libuv internals: process spawning lock discipline, Apple stream select-thread support, signal/process once-init guards, and general worker-thread utilities.
- The semaphore and condvar abstractions allow higher-level libuv code to avoid per-platform synchronization branches.

## Risks
- Behavior differs significantly by platform, especially semaphore implementation and thread naming support; bugs may appear only on one libc/OS combination.
- Custom semaphore fallback preserves ABI by storing a pointer inside `uv_sem_t`, which is subtle and easy to misuse if structure assumptions change.
- Many failure paths `abort()` on unexpected pthread errors, treating synchronization failures as fatal rather than recoverable.

## Test/Build Signals
- The file is full of platform gates and defensive comments about musl, glibc bugs, and macOS quirks, showing it is a portability-heavy core subsystem.
- Useful validation covers explicit stack sizing, semaphore behavior on old/new glibc, timed waits, affinity round-trips, and thread naming on supported platforms.
- Assertions and fatal aborts indicate libuv expects these primitives to be reliable foundations, not soft-failure APIs.
