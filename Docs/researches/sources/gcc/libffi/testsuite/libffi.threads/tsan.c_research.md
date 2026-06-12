# Research: sources/gcc/libffi/testsuite/libffi.threads/tsan.c

## Purpose
Thread-safety regression that repeatedly allocates, prepares, executes, and frees libffi closures from multiple threads at once, aiming to surface races that thread sanitizers or stressed runtimes would detect.

## Important APIs/Data Structures
- `callback`: closure target that averages two floats and writes the float result to `ret`.
- `thread_func`: per-thread worker that optionally waits on a barrier, prepares a float CIF, allocates a closure, installs `callback`, invokes it once, and frees the closure.
- `pthread_barrier_t barrier`: optional synchronization primitive used when `_POSIX_BARRIERS` is available to align thread start times.
- `ffi_closure_alloc`, `ffi_prep_cif`, `ffi_prep_closure_loc`, `ffi_closure_free`: libffi APIs under concurrent use.

## Control Flow
1. Initialize a `pthread_t` array and, when supported, a barrier sized to all worker threads.
2. Spawn `NUM_THREADS` workers that each build their own CIF and closure, call the generated float callback once, and free the closure.
3. Join all threads, destroy the barrier if present, and print `Completed` on success.

## Dependencies
- Depends on `ffitest.h`, `pthread`, and standard I/O/stdlib headers.
- Relies on libffi closure allocation and preparation being safe when many threads do the work independently.
- Uses no shared libffi objects between threads other than library-global state, which is what makes it a race detector rather than a shared-CIF logic test.

## Integration Points
- Useful under ThreadSanitizer or similar tools because the code deliberately creates many short-lived concurrent closure lifecycles.
- Complements functional ABI tests by probing allocator, trampoline, and closure-global synchronization paths.
- The optional barrier makes race windows more likely by synchronizing thread entry into the hot path.

## Risks
- The test does not check the callback return numerically, so its main value is absence of crashes, races, or sanitizer reports.
- On systems without `_POSIX_BARRIERS`, thread starts are less synchronized and some races may become harder to reproduce.
- The worker reuses `arg` as the code pointer destination for `ffi_closure_alloc`, which is intentional but slightly opaque to readers.

## Test/Build Signals
- Contains DejaGNU directive `dg-do run `.
- Includes: `ffitest.h`, `pthread.h`, `stdio.h`, `stdlib.h`.
- Prints `Completed` only after all threads join successfully.
