# Research: sources/cmake/Utilities/cmlibuv/src/win/thread.c

## Purpose
This file provides the Windows implementations of libuv’s threading and synchronization primitives: one-time initialization, threads, thread names, affinity helpers, TLS keys, mutexes, rwlocks, semaphores, condition variables, and related utilities.

## Important APIs/data structures
- `uv_once()` plus `uv__once_inner()`: wrapper around `InitOnceExecuteOnce`.
- `uv_thread_t`, `struct thread_ctx`, `uv__thread_start()`, `uv_thread_create_ex()`, `uv_thread_join()`, `uv_thread_detach()`, `uv_thread_self()`.
- Global TLS for self-identification: `uv__current_thread_key` guarded by `uv__current_thread_init_guard`.
- Thread naming support: `pGetThreadDescription`, `pSetThreadDescription`, `uv_thread_setname()`, `uv_thread_getname()`.
- Synchronization primitives: `uv_mutex_*`, `uv_rwlock_*`, `uv_sem_*`, `uv_cond_*`, `uv_key_*`.

## Control flow
- `uv_thread_create_ex()` validates and page-aligns stack size, allocates a `thread_ctx`, creates the thread suspended with `_beginthreadex`, stores the thread handle into the context, then resumes it.
- `uv__thread_start()` copies and frees the heap context, ensures the TLS key exists, stores the thread’s own handle in TLS, and invokes the user entry function.
- `uv_thread_self()` returns the TLS-stored thread handle when available; for threads not created by libuv, it duplicates the current pseudo-handle and stores that real HANDLE in TLS on first use.
- `uv_thread_setaffinity()` and `uv_thread_getaffinity()` translate between libuv byte-mask arrays and Windows affinity bitmasks while validating against the process affinity mask.
- Thread naming uses delayed symbol lookup from `api-ms-win-core-processthreads-l1-1-3.dll`; if present, names are converted between UTF-8 and UTF-16 and applied/read with `SetThreadDescription` and `GetThreadDescription`.
- The remaining functions are mostly thin wrappers over Win32 synchronization and TLS APIs, translating Windows failures into libuv error codes where appropriate.

## Dependencies
- `uv.h` and `internal.h` for type definitions and helper functions like `uv_translate_sys_error`, `uv__convert_utf8_to_utf16`, and `uv__copy_utf16_to_utf8`.
- Windows APIs for threads, affinity, condition variables, SRW locks, semaphores, and TLS.
- CRT `_beginthreadex` to create threads in a CRT-safe way.

## Integration points
- This file backs all higher-level libuv concurrency features on Windows.
- `uv_once()` and TLS setup are used internally by this file and potentially by many other Windows backend components.
- Thread naming APIs are optional runtime integrations based on OS support and are surfaced through the public libuv thread API.

## Risks
- `uv_thread_t` is treated as HANDLE-like storage; ABI assumptions are guarded by static asserts but still tightly coupled to Windows handle semantics.
- Affinity helpers use bit operations on `DWORD_PTR`, so behavior is constrained by process mask width and `uv_cpumask_size()`.
- `uv_thread_self()` duplicates and caches real handles for non-libuv threads; those handles persist in TLS until thread teardown and rely on process lifetime/cleanup assumptions.
- Condition variable timed waits convert nanoseconds-ish timeout input through `(DWORD)(timeout / 1e6)`, so very large values or precision expectations need consistent cross-platform interpretation.

## Test/build signals
- Build signals: depends on modern Windows APIs for SRW locks/condition variables and optionally thread-description APIs.
- High-value tests include thread create/join/detach, stack-size validation, thread naming on supported/unsupported Windows versions, affinity round-trips, and synchronization primitive correctness under contention.
