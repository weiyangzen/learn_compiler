# Research: sources/cmake/Utilities/cmlibuv/src/unix/kqueue.c

## Purpose
Implements the BSD/macOS `kqueue` event-loop backend, including generic fd polling and the non-Linux `uv_fs_event_t` watcher path. On macOS it also coordinates with the separate FSEvents backend for directory watches.

## Important APIs/data structures
- Backend lifecycle: `uv__kqueue_init`, `uv__io_fork`, `uv__io_check_fd`, `uv__io_poll`, `uv__platform_invalidate_fd`.
- Filesystem events: `uv__fs_event`, `uv_fs_event_init`, `uv_fs_event_start`, `uv_fs_event_stop`, `uv__fs_event_close`.
- Helper: `uv__kqueue_delete`.
- Uses `struct kevent`, loop watcher arrays, `uv__io_t`, and `uv_fs_event_t`.

## Control flow
- `uv__kqueue_init` creates the backend `kqueue` fd and marks it close-on-exec.
- `uv__io_poll` drains `loop->watcher_queue`, translates pending watcher interest masks into `EV_ADD` registrations, then enters `kevent`.
- Returned kevents are decoded by filter:
  - `EVFILT_PROC` marks child-process handles for reaping.
  - `EVFILT_USER` wakes async internal signaling.
  - `EVFILT_VNODE` dispatches file-system events through `uv__fs_event`.
  - `EVFILT_READ`, `EVFILT_WRITE`, and `EV_OOBAND` are translated into libuv poll flags and dispatched to the watcher callback.
- Signal watchers are deferred until the end of the batch so regular I/O runs first.
- `uv__platform_invalidate_fd` mutates the in-flight event array to suppress stale events after a descriptor is closed/reused.
- `uv_fs_event_start` opens the target path and:
  - on modern macOS directories, prefers `uv__fsevents_init` unless the loop has forked past the CF run loop safety boundary;
  - otherwise registers the opened fd as a one-shot `EVFILT_VNODE` watcher.
- `uv__fs_event` maps vnode notes to `UV_CHANGE` or `UV_RENAME`, derives a basename when possible, invokes the user callback, then rearms the one-shot vnode watcher.
- `uv_fs_event_stop` tears down either the FSEvents path or the fd watcher and frees the copied path.

## Dependencies
- BSD/macOS kernel event APIs from `<sys/event.h>`.
- Libuv loop internals from `internal.h`.
- On macOS, direct dependency on `fsevents.c` helpers and atomic fork-state tracking.

## Integration points
- Selected by platform-specific loop initialization code such as `netbsd.c` and other BSD ports through `uv__platform_loop_init`.
- Works with `loop.c` watcher queues and common `uv__io_cb` dispatch.
- Hands directory watch work to `fsevents.c` on supported macOS configurations.

## Risks
- Regular files, directories, and on Darwin FIFOs are explicitly rejected in `uv__io_check_fd`; callers must respect that or risk `UV_EINVAL`.
- Vnode watches are one-shot and must be rearmed after every callback; any missed rearm loses future notifications.
- The backend stores temporary event-array pointers in `loop->watchers[loop->nwatchers...]` during polling, so invalidation logic depends on that convention remaining stable.
- Fork behavior on macOS is intentionally degraded for CFRunLoop/FSEvents state; post-fork directory watch semantics differ from pre-fork behavior.

## Test/build signals
- Build signals: file is compiled on BSD-family systems and macOS, with conditional behavior for modern Apple SDKs.
- Tests should cover normal I/O polling, child watcher wakeups, stale-fd invalidation, file watch rename/change mapping, directory watch routing to FSEvents on macOS, and post-fork event-loop recovery.
