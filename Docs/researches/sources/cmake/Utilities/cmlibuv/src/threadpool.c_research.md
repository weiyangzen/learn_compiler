# Research: sources/cmake/Utilities/cmlibuv/src/threadpool.c

## Purpose
This file implements libuv’s global worker threadpool and the generic work/cancellation APIs built on top of it. It is the execution backend for `uv_queue_work()`, async random generation, filesystem requests, and several resolver-style operations.

## Important APIs/Data Structures
- Global scheduling state: `once`, `cond`, `mutex`, `idle_threads`, `slow_io_work_running`, `nthreads`, `threads`, `wq`, `slow_io_pending_wq`, `run_slow_work_message`, and `exit_message`.
- Public/internal entry points: `uv__work_submit()`, `uv__work_done()`, `uv_queue_work()`, `uv_cancel()`, and `uv__threadpool_cleanup()`.
- Core worker routine: `worker(void* arg)`.
- Internal helpers: `post()`, `init_threads()`, `init_once()`, `reset_once()`, `uv__work_cancel()`, `uv__queue_work()`, and `uv__queue_done()`.
- `enum uv__work_kind` distinguishes normal CPU work from slow I/O work.

## Control Flow
- First use calls `uv_once(&once, init_once)`, which optionally installs a `pthread_atfork()` child reset hook and spins up the worker threads.
- `uv__work_submit()` binds a `struct uv__work` to a loop and posts it to either the main queue or the slow-I/O queue.
- Each worker thread waits on the global condition variable, enforces a threshold on concurrently running slow-I/O tasks, dequeues work, runs `w->work()`, then posts completion back to the originating loop’s `wq` and wakes that loop through `wq_async`.
- `uv__work_done()` drains the loop-local completion queue in the event-loop thread, maps canceled work to `UV_ECANCELED`, invokes the per-request `done` callback, and updates loop metrics.
- `uv_cancel()` dispatches by request type to the embedded `struct uv__work` and tries to remove queued-but-not-yet-running work; executing work returns `UV_EBUSY`.

## Dependencies
- Internal headers: `uv-common.h` and on Unix `unix/internal.h`.
- Queue primitives from `queue.h` via the broader internal headers.
- Threading primitives: `uv_thread_*`, `uv_mutex_*`, `uv_cond_*`, `uv_sem_*`, `uv_async_send()`, and request registration helpers.
- C library: `stdlib.h`, `atoi()`, `memcpy()`.

## Integration Points
- `random.c` uses `uv__work_submit()` for async RNG.
- Filesystem, `getaddrinfo`, `getnameinfo`, and `uv_work_t` all share this substrate through embedded `work_req` fields.
- The event loop owns loop-local completion queues and the `wq_async` handle that wakes `uv__work_done()`.
- Fork handling matters on Unix because the pool is global while loops are per-process.

## Risks
- The code coordinates a global mutex with per-loop mutexes and explicitly warns against holding both together; changes here can deadlock cancellation paths.
- Slow-I/O throttling uses a synthetic queue marker and shared counters, which is efficient but easy to misread.
- Because the pool is global, environment-driven sizing (`UV_THREADPOOL_SIZE`) and lifecycle cleanup can affect unrelated subsystems in the same process.

## Test/Build Signals
- The default pool size is four threads, capped at `1024`, with an 8 MB stack size configured for each thread.
- `abort()` is used on many initialization failures, so libuv treats threadpool startup as mandatory once requested.
- The code contains explicit fork-reset logic on non-Windows builds, signaling that multiprocess correctness is part of the supported contract.
