# Research: sources/cmake/Utilities/cmlibuv/include/uv/linux.h

## Purpose
`uv/linux.h` adds Linux-specific loop and fs-event storage to libuv's Unix ABI layer.

## Important APIs/Data Structures
- `UV_PLATFORM_LOOP_FIELDS` contributes `inotify` watcher state, a watcher table pointer, and `inotify_fd`.
- `UV_PLATFORM_FS_EVENT_FIELDS` contributes a watcher queue and watch descriptor `wd`.

## Control Flow
- This header has only compile-time macro flow.
- The injected fields support the Linux backend's inotify-based fs-event lifecycle and loop bookkeeping.

## Dependencies
- Depends on `uv__io_t` and `uv__queue` being defined in the including Unix header.

## Integration Points
- Included by `uv/unix.h` when `__linux__` is active.
- Backend files like `src/unix/linux.c` expect these fields to exist inside public loop and fs-event structs.

## Risks
- The watcher table is typed as `void*`, which hides its structure and increases coupling to backend implementation details.
- Struct layout must stay in lockstep with Linux backend code.

## Test/Build Signals
- Linux-specific fs-event and loop tests are the main validation path.
- Because this file only contributes storage, successful compilation plus inotify runtime behavior are the strongest signals.
