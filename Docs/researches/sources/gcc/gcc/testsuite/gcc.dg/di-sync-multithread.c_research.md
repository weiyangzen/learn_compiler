# Research: sources/gcc/gcc/testsuite/gcc.dg/di-sync-multithread.c

## Purpose
test of long long atomic ops performed in parallel in 3 pthreads #define DEBUGIT 1

## Important APIs/Data Structures
- Functions/helpers: fprintf, worker, __sync_and_and_fetch, __sync_fetch_and_and, sched_yield, DOABORT, __sync_fetch_and_xor, __sync_add_and_fetch, pthread_exit, main, and 6 more
- Macros: DOABORT
- Data structures: struct threadwork

## Control Flow
Runtime-driven test. Helpers `fprintf, worker, __sync_and_and_fetch, __sync_fetch_and_and, sched_yield, DOABORT, __sync_fetch_and_xor, __sync_add_and_fetch, and 7 more` prepare conversions or worker routines; `main` initializes pthread/barrier state, starts worker threads, releases them in a controlled order, and aborts on any mismatch or thread API failure.

## Dependencies
- DejaGnu mode: run }.
- Compiler options: -pthread -std=gnu99, -march=pentium.
- Effective-target requirements: sync_long_long_runtime, pthread_h, pthread.
- Includes: pthread.h, unistd.h, windows.h, stdio.h.

## Integration Points
- Exercises generic GCC testsuite harness behavior or diagnostic formatting outside the DFP-specific subtree.

## Risks
- Threaded tests are vulnerable to scheduler-sensitive mistakes in per-thread rounding state or synchronization ordering.
- A libc or target without the required pthread/fenv support will skip the test rather than expose the compiler behavior.

## Test/Build Signals
- Harness action: run }.
- Active options: -pthread -std=gnu99, -march=pentium.
- Requires sync_long_long_runtime, pthread_h, pthread.
- Runtime success is encoded as reaching program exit without `__builtin_abort`/`abort`.
