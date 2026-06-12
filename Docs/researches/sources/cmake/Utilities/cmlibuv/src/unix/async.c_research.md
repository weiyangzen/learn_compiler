# Research: sources/cmake/Utilities/cmlibuv/src/unix/async.c

## Purpose
This file implements Unix `uv_async_t` and the loop-global async wakeup mechanism. It provides the cross-thread notification path that lets worker threads and foreign threads wake an event loop safely.

## Important APIs/Data Structures
- Public/user-facing APIs: `uv_async_init()` and `uv_async_send()`.
- Internal lifecycle APIs: `uv__async_close()`, `uv__async_io()`, `uv__async_stop()`, and `uv__async_fork()`.
- Startup/wakeup helpers: `uv__async_start()`, `uv__async_send(uv_loop_t*)`, and `uv__async_spin()`.
- Per-handle state uses `handle->pending` and `handle->u.fd` as atomic pending/busy flags.
- On some kqueue systems, runtime detection state is kept in `kqueue_runtime_detection_guard` and `kqueue_evfilt_user_support`.

## Control Flow
- `uv_async_init()` ensures the loop-level wakeup fd exists, initializes the handle, links it into `loop->async_handles`, and marks it active.
- `uv_async_send()` uses atomics to avoid duplicate wakeups: it increments the busy flag, sets `pending`, and only pokes the loop if the previous pending value was zero.
- The actual wakeup path writes to an `eventfd`, triggers an `EVFILT_USER`, or writes a byte to a nonblocking pipe depending on platform support.
- When the loop receives the wakeup, `uv__async_io()` drains the fd, rotates the async-handle list to avoid starvation, atomically clears each pending flag, and runs callbacks for handles that were signaled and still have `async_cb`.
- Close and stop logic spin until no foreign thread is inside the critical section for a handle, then remove it safely from the loop list and close the underlying wakeup fds.

## Dependencies
- Internal headers: `uv.h`, `internal.h`.
- Queue primitives through `loop->async_handles`.
- Platform wakeup mechanisms: Linux `eventfd`, generic nonblocking pipes, or kqueue `EVFILT_USER`.
- C library/system headers: `errno.h`, `stdatomic.h`, `unistd.h`, `sched.h`, `assert.h`.

## Integration Points
- `threadpool.c` uses `uv_async_send(&loop->wq_async)` to notify loops about completed work.
- `core.c` dispatches `UV__ASYNC_IO` callbacks into `uv__async_io()` through `uv__io_cb()`.
- Loop fork handling must call `uv__async_fork()` so inherited child loops recreate pid-bound wakeup descriptors.

## Risks
- The algorithm relies on subtle atomic ordering and the separate busy/pending flags; casual changes can reintroduce lost wakeups or close-time races.
- Platform divergence is significant: eventfd, EVFILT_USER, and pipe-based wakeups all have different semantics and failure modes.
- The spin-and-yield close path is intentionally low-level; performance or livelock regressions would be easy to introduce with small changes.

## Test/Build Signals
- Linux builds prefer `eventfd`; BSD-like kqueue builds may use `EVFILT_USER` only after runtime validation; all others fall back to pipes.
- The file uses `abort()` for unexpected wakeup I/O failures, so it assumes the async channel is a foundational invariant once created.
