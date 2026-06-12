# Research: sources/cmake/Utilities/cmlibuv/include/uv/darwin.h

## Purpose
`uv/darwin.h` injects macOS-specific semaphores, CoreFoundation-related loop state, fs-event storage, and stream-private fields into libuv's Unix ABI.

## Important APIs/Data Structures
- On Apple targets, `UV_PLATFORM_SEM_T` is mapped to Mach `semaphore_t`.
- `UV_PLATFORM_LOOP_FIELDS` adds CoreFoundation thread state, mutexes, semaphores, and a signal queue to the loop.
- `UV_PLATFORM_FS_EVENT_FIELDS` adds path tracking, CoreFoundation callback plumbing, event queues, error state, and synchronization fields.
- `UV_STREAM_PRIVATE_PLATFORM_FIELDS` adds a `void* select` field.
- Defines `UV_HAVE_KQUEUE 1`.

## Control Flow
- The header is activated through `uv/unix.h` on Darwin builds.
- Its fields support two important backend flows: `kqueue`-based event dispatch and CoreFoundation-backed filesystem event bridging.
- The Mach semaphore typedef changes which semaphore implementation Unix threading code binds to on macOS.

## Dependencies
- Includes Mach and TargetConditionals headers when building on Apple platforms.
- Depends on `uv_thread_t`, `uv_mutex_t`, `uv_sem_t`, `uv_async_t`, and `uv__queue` declarations from `uv/unix.h`/`uv.h`.

## Integration Points
- Works with `src/unix/darwin.c`, `src/unix/fsevents.c`, and `src/unix/kqueue.c`, which are selected in the CMake build.
- Alters the concrete storage inside public loop, stream, and fs-event structs while preserving the generic API in `uv.h`.

## Risks
- This file embeds substantial platform-private state into public structs, so Darwin ABI drift is easy to introduce accidentally.
- CoreFoundation-related fields are opaque pointers here, increasing the chance of hidden coupling to backend source expectations.

## Test/Build Signals
- macOS builds need both compilation coverage and runtime coverage for fs events, loop wakeups, and semaphore-backed synchronization.
- `UV_HAVE_KQUEUE` and Mach semaphore substitution make Darwin behavior distinct from generic POSIX builds.
