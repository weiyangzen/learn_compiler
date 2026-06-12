# Research: sources/cmake/Utilities/cmcurl/lib/easy_lock.h

## Purpose
Defines the lightweight lock abstraction used to make global initialization in `easy.c` thread-safe across Windows, C11 atomics, POSIX mutexes, or no-lock fallback builds.

## Important APIs/data structures
- `GLOBAL_INIT_IS_THREADSAFE` marker when a supported lock backend exists.
- Backend-specific `curl_simple_lock` type and `CURL_SIMPLE_LOCK_INIT`.
- `curl_simple_lock_lock()` / `curl_simple_lock_unlock()` as either macros or inline functions.

## Control flow
- On Windows, the lock is an `SRWLOCK`.
- On C11-atomic builds, the inline locker uses a spin lock with `atomic_exchange_explicit`, relaxed polling, and optional architecture-specific pause/yield instructions.
- On POSIX-thread builds, it maps directly to `pthread_mutex_*`.
- If none apply, it undefines `GLOBAL_INIT_IS_THREADSAFE`, signaling callers to skip locking.

## Dependencies
- `curl_setup.h`.
- Optional `<stdatomic.h>`, `<sched.h>`, or POSIX thread headers through build configuration.
- Consumed directly by [`easy.c`](sources/cmake/Utilities/cmcurl/lib/easy.c).

## Integration points
- `easy.c` wraps global init/cleanup calls in `global_init_lock()` / `global_init_unlock()` macros backed by this header.

## Risks
- The spin-lock backend is simple and portable but can waste CPU under contention.
- Behavior depends heavily on compile-time feature detection; an unexpected build configuration can silently downgrade to non-thread-safe global init.

## Test/build signals
- Build logs and platform macros determine which backend is active.
- The presence or absence of `GLOBAL_INIT_IS_THREADSAFE` materially changes runtime guarantees.
