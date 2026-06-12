# Research: sources/cmake/Utilities/cmzstd/lib/common/threading.c

## Purpose
`threading.c` provides the implementation pieces behind the platform-neutral threading wrapper declared in `threading.h`. It mainly supplies Windows thread creation/join logic and debug-mode POSIX allocation-backed mutex/condition wrappers.

## Important APIs/data structures
- Windows APIs: `ZSTD_pthread_create()` and `ZSTD_pthread_join()`.
- Windows helper structures/functions:
  - `ZSTD_thread_params_t`, which packages the user start routine, argument, and initialization handshake state.
  - `worker()`, the `_beginthreadex` entry point.
- Debug POSIX helpers: `ZSTD_pthread_mutex_init()`, `ZSTD_pthread_mutex_destroy()`, `ZSTD_pthread_cond_init()`, and `ZSTD_pthread_cond_destroy()` for `DEBUGLEVEL >= 1`.
- `g_ZSTD_threading_useless_symbol` exists solely to avoid an empty-translation-unit warning when no specialized implementation is active.

## Control flow
- On Windows multithreaded builds, `ZSTD_pthread_create()` initializes a stack-allocated `ZSTD_thread_params_t`, sets up a mutex/condition pair, and spawns `_beginthreadex(worker, &thread_param, ...)`.
- The spawned `worker()` copies out the user callback and argument, signals the creator that initialization is complete, and only then invokes the actual start routine. This handshake ensures the new thread no longer depends on the creator’s stack frame before `ZSTD_pthread_create()` returns.
- `ZSTD_pthread_create()` waits on that initialization condition, then destroys the temporary synchronization objects and returns success or an OS error.
- `ZSTD_pthread_join()` waits indefinitely on the Windows handle, closes it, and maps the wait result into either success, `EINVAL`, or `GetLastError()`.
- On non-Windows multithreaded debug builds, mutexes and condition variables are heap-allocated wrapper pointers. The init/destroy helpers allocate/free the underlying `pthread_*` objects so misuse is more visible through crashes or sanitizer leaks.

## Dependencies
- `threading.h` supplies the wrapper API and platform selection.
- Windows code depends on `<process.h>`, `<errno.h>`, and Win32 synchronization primitives exposed by `threading.h`.
- Debug POSIX code includes `zstd_deps.h` with `ZSTD_DEPS_NEED_MALLOC` to access `ZSTD_malloc()` and `ZSTD_free()`.
- Assertions come indirectly from `threading.h` including `debug.h`.

## Integration points
- `pool.c` relies on these wrappers for worker management and synchronization without having to care about Win32 vs pthread details.
- The Windows creation handshake is particularly important for callers like the pool layer that pass pointers to stack-local thread-start parameters.
- The debug POSIX mode integrates with sanitizer/debug workflows by making uninitialized or leaked sync objects more obvious.

## Risks
- The Windows thread-creation path depends on the initialization handshake being correct; removing it would create a use-after-scope bug because `_beginthreadex` receives a pointer to stack storage.
- `ZSTD_pthread_join()` closes the handle unconditionally after waiting, so double-join or external handle ownership would be unsafe.
- Debug-mode POSIX wrappers intentionally diverge from release representation, which is useful for bug finding but means code must never assume mutex/cond objects are value types when `DEBUGLEVEL >= 1`.

## Test/build signals
- Distinct implementations exist for Windows multithreaded builds and POSIX debug builds; each should compile independently.
- The comments explicitly state that the debug implementation is intended to crash or leak under misuse, which is a deliberate test signal rather than an incidental behavior.
- Error returns from `_beginthreadex`, `WaitForSingleObject()`, and pthread init/destroy functions are surfaced directly and can be exercised in fault-injection or platform tests.
