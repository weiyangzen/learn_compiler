# Research: sources/cmake/Utilities/cmlibuv/src/unix/stream.c

## Purpose
Implements the shared Unix stream state machine used by TCP, named pipes, and TTY-like handles: open, accept, connect completion, read, write, shutdown, close, and IPC fd passing.

## Important APIs/Data Structures
- Core exported/internal APIs: `uv__stream_init`, `uv__stream_open`, `uv_accept`, `uv_listen`, `uv_shutdown`, `uv_write2`, `uv_write`, `uv_try_write2`, `uv__read_start`, `uv_read_stop`, `uv__stream_close`, `uv_stream_set_blocking`.
- Internal state-machine helpers: `uv__server_io`, `uv__stream_io`, `uv__stream_connect`, `uv__write`, `uv__read`, `uv__drain`, `uv__stream_recv_cmsg`, `uv__stream_queue_fd`.
- Central data structures are `uv_stream_t`, its `io_watcher`, write queues, `accepted_fd`, `queued_fds`, connect/shutdown requests, and optional Apple-only `uv__stream_select_t`.

## Control Flow
- Initialization seeds all stream bookkeeping and lazily opens a spare `emfile_fd` used to shed load when `accept()` hits descriptor limits.
- Accept/listen flow uses `uv__server_io()` to accept one fd, store it in `accepted_fd`, fire `connection_cb`, and pause acceptance until the user calls `uv_accept()`.
- Write flow enqueues `uv_write_t` requests, attempts immediate writes if possible, falls back to `POLLOUT` watching on `UV_EAGAIN`, and moves completed requests to a secondary queue so callbacks run in a consistent phase.
- Read flow allocates buffers via user callback, performs `read()` or `recvmsg()` for IPC pipes, processes SCM_RIGHTS ancillary data into `accepted_fd`/`queued_fds`, and handles EOF/error transitions.
- Connect completion is unified in `uv__stream_connect()`, which inspects `SO_ERROR`, reports delayed synchronous errors on the next tick, and cancels queued writes on failure.
- Close/shutdown logic drains outstanding writes, optionally performs `shutdown(SHUT_WR)`, tears down Apple select threads if present, closes fds, and disposes queued inbound descriptors.

## Dependencies
- Shared watcher/handle framework, queue utilities, request lifecycle helpers, and backend polling hooks.
- Unix socket and I/O syscalls: `accept`, `read`, `writev`, `sendmsg`, `recvmsg`, `shutdown`.
- Platform-specific helpers from `tcp.c`, `pipe.c`, and Apple-only `select`/`kqueue` fallback support.

## Integration Points
- `tcp.c` and `pipe.c` are thin policy layers over this common implementation.
- Process spawning, IPC handle passing, and generic `uv_poll`/loop backends all rely on the correctness of this state machine.
- On Apple, the file also bridges non-kqueue-compatible fds into the main loop through a helper thread and `uv_async_t`.

## Risks
- This file carries complex queue, callback, and fd-ownership invariants; incorrect ordering can cause leaks, duplicate callbacks, or use-after-close bugs.
- IPC descriptor receipt is especially subtle, including a z/OS-specific extra recvmsg loop for control-message draining.
- The Apple select-thread fallback adds concurrency and semaphore coordination to an otherwise single-threaded event path.

## Test/Build Signals
- Dense assertions, explicit starvation counters, and numerous platform-specific branches indicate this is a core correctness hotspot.
- Useful tests include partial writes, queued writes after connect, EOF/hangup interplay, EMFILE accept shedding, SCM_RIGHTS send/receive, and close-while-callback-active behavior.
- Successful compilation across many Unix variants is itself significant because this file depends on a wide mix of optional socket and thread features.
