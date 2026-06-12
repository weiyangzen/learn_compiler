# Research: sources/gcc/libbacktrace/ttest.c

## Purpose
Exercises `backtrace_full` under concurrent use from multiple POSIX threads.

## Important APIs and Data Structures
- `test1_thread` is the `pthread_create` entry point.
- `f2` and `f3` create a predictable stack shape.
- `test1` spawns and joins `THREAD_COUNT` worker threads.
- Uses shared result structures and callbacks from `testlib.h`.

## Control Flow
Each thread runs the same non-inlined call chain and returns its local failure count as a pointer-sized integer. Inside `f3`, the thread captures a full backtrace, checks that at least three frames were returned, and validates file/line/function tuples. `test1` aggregates results across ten concurrent joins and prints one PASS/FAIL summary.

## Dependencies
Depends on `pthread` APIs, libbacktrace stack walking, and the common test harness helpers.

## Integration Points
This test specifically validates the thread-safe behavior promised by `backtrace_create_state(..., BACKTRACE_SUPPORTS_THREADS, ...)` and the atomic list/allocator logic used elsewhere in the library.

## Risks
Thread scheduling does not affect expected content, but toolchain optimizations can, hence the explicit noinline pattern. Returning counts through `void *` relies on the common GCC test environment treating small integers as pointer-sized round trips.

## Test/Build Signals
Guarded by `BACKTRACE_SUPPORTED` and `BACKTRACE_SUPPORTS_THREADS`, so it only runs where threaded unwinding is expected to work. A passing run is a strong signal that shared state and symbol/fileline caches are safe under parallel reads.
