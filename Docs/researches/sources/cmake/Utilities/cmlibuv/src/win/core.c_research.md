# Research: sources/cmake/Utilities/cmlibuv/src/win/core.c

## Purpose
Implements the Windows event-loop core for libuv: global library initialization, per-loop setup/teardown, IOCP polling, pending request dispatch, endgame processing, loop run semantics, and a small set of Windows-specific helpers such as file-descriptor extraction and socket option access.

## Important APIs/data structures
- Global initialization and loop tracking: `uv__once_init`, `uv__init`, `uv__loops_init`, `uv__loops_add`, `uv__loops_remove`, `uv__wake_all_loops`.
- Loop lifecycle: `uv_loop_init`, `uv__loop_close`, `uv__loop_configure`, `uv_loop_alive`, `uv_backend_timeout`, `uv_run`.
- Polling and dispatch: `uv__poll`, `uv__process_reqs`, `uv__process_endgames`, `uv__insert_pending_req`.
- Helpers: `uv_update_time`, `uv_fileno`, `uv__socket_sockopt`, `uv_cpumask_size`, `uv__getsockpeername`, `uv_backend_fd`, `uv_loop_fork`.
- Important state: global `uv__loops` registry guarded by `uv__loops_lock`; per-loop `iocp`, `pending_reqs_tail`, `endgame_handles`, worker-queue async handle, timer heap, watcher lists, and `internal_fields` containing metrics state.

## Control flow
Library startup is guarded by `uv_once`. `uv__init` configures Windows error/CRT handling, initializes internal subsystems (`winapi`, winsock, fs, signals, console, utilities, wakeup detection), and prepares global loop tracking. `uv_loop_init` then allocates a completion port, zeroed internal fields, metrics lock, timer heap, watcher queues, worker-queue mutex, and an internal `wq_async` handle used to wake the loop for threadpool completions.

`uv_run` is the central event-loop driver. It checks liveness, optionally runs timers up front for `UV_RUN_DEFAULT`, then iterates while the loop is alive and not stopped. Each iteration processes pending requests, idle and prepare watchers, computes poll timeout, increments metrics, blocks in `uv__poll`, drains immediate callbacks up to a fixed bound to avoid starvation, updates idle-time metrics, runs check watchers, processes endgames, updates time, runs timers, and recalculates liveness.

`uv__poll` wraps `GetQueuedCompletionStatusEx`. Successful dequeues convert `OVERLAPPED` completions into `uv_req_t` pointers and append them to the circular pending-request queue. Timeout handling is careful: when idle metrics are enabled it may poll in short steps, updates provider idle time after each wait, and compensates for early wakeups by recomputing remaining timeout with exponential backoff on repeated early returns.

`uv__process_reqs` fans pending requests back out by type, delegating stream request kinds to TCP/pipe/TTY processors and dispatching UDP, async, signal, poll, process-exit, and fs-event completions directly. `uv__process_endgames` then finalizes close/endgame work by handle type.

## Dependencies
- Internal headers: `uv.h`, `internal.h`, `queue.h`, `handle-inl.h`, `heap-inl.h`, `req-inl.h`.
- Windows APIs: IOCP (`CreateIoCompletionPort`, `GetQueuedCompletionStatusEx`, `PostQueuedCompletionStatus`), handle/socket operations, CRT invalid-parameter/report hooks, `CloseHandle`.
- Many backend-specific processors defined elsewhere: TCP, pipe, TTY, UDP, poll, timer, async, signal, process, fs-event, fs-poll, and threadpool callbacks.

## Integration points
- This file is the hub that ties all Windows handle types into one event-loop execution model.
- `win/async.c`, `win/fs-event.c`, UDP/TCP backends, and threadpool code all rely on the pending-request queue and endgame scheduling implemented here.
- Metrics helpers declared in `uv-common.h` and implemented in `uv-common.c` are consumed here to measure loop count, event count, and idle-provider time.
- `uv__wake_all_loops` is called by power-resume detection in `win/detect-wakeup.c`.

## Risks
- The loop holds both global and per-loop mutable state; errors in `uv__loops_add/remove` or `uv__insert_pending_req` can corrupt wakeup routing or request ordering.
- Request dispatch is type-driven with `assert(0)` fallthroughs, so any mismatch between posted request types and registered processors is fatal in debug and undefined in release.
- Timeout and idle-metrics logic is subtle and Windows-specific; changes can easily cause busy loops, lost idle accounting, or delayed callbacks.
- `uv_loop_close` assumes all non-internal handles and active requests are gone before teardown; leaks or half-closed handles surface as `UV_EBUSY`.

## Test/build signals
- `_DEBUG`, `_MSC_VER`, `__MINGW64_VERSION_MAJOR`, and CRT-version branches mean compiler/runtime coverage matters, not just OS coverage.
- Assertions heavily protect queue integrity, handle-type dispatch, and teardown invariants, so debug builds are an important correctness signal.
- Successful integration tests should cover timers, threadpool wakeups, async notifications, fs events, and loop shutdown on Windows specifically; `uv_backend_fd` and `uv_loop_fork` intentionally report `UV_ENOSYS`/`-1`.
