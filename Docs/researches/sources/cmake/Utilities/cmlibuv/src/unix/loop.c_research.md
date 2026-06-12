# Research: sources/cmake/Utilities/cmlibuv/src/unix/loop.c

## Purpose
Owns Unix `uv_loop_t` initialization, teardown, fork repair, and selected loop configuration flags for the libuv event loop core.

## Important APIs/data structures
- Exported/internal functions: `uv_loop_init`, `uv_loop_fork`, `uv__loop_close`, `uv__loop_configure`.
- Main internal state: `uv__loop_internal_fields_t` allocated into `loop->internal_fields`.
- Loop queues/heaps initialized here: timer heap, work queue, idle/check/prepare queues, handle queue, pending queue, watcher queue, process handle queue.

## Control flow
- `uv_loop_init` zeroes the loop while preserving `loop->data`, allocates internal fields, initializes metrics lock/state, queue/heaps, timestamps, descriptor sentinels, and platform/process/async infrastructure in sequence.
- Initialization order matters:
  - platform backend via `uv__platform_loop_init`
  - global signal init and per-loop process/signal support
  - `cloexec` rwlock
  - work queue mutex
  - internal async handle `wq_async` for threadpool completions
- Failure paths unwind in reverse order, cleaning platform, signals, locks, backend fd, watchers array, and internal fields.
- `uv_loop_fork` asks the platform backend, async machinery, and signal loop to repair post-fork state, then forces pending watcher re-registration by queueing active watchers whose desired events remain set.
- `uv__loop_close` destroys backend/process/async state, checks that threadpool work and active requests are gone, frees watcher arrays, destroys metrics lock, and releases `internal_fields`.
- `uv__loop_configure` enables idle-time metrics, Linux `UV_LOOP_USE_IO_URING_SQPOLL`, or `SIGPROF` blocking, rejecting unsupported options or invalid blocked signals.

## Dependencies
- Uses `heap-inl.h`, `uv/tree.h`, and many internal primitives declared in `internal.h`.
- Delegates platform-specific setup/teardown to files such as `linux.c`, `netbsd.c`, or `kqueue.c`.
- Depends on signal, process, async, and work-queue subsystems defined elsewhere in libuv.

## Integration points
- This file is the canonical constructor/destructor path for `uv_loop_t`, so nearly every subsystem in libuv depends on its initialization guarantees.
- Post-fork handling coordinates directly with the platform backend and watcher arrays used by `uv__io_poll`.
- Loop options set here influence behavior deep in backend code, especially metrics collection and Linux `io_uring` use.

## Risks
- Error unwinding is complex and must stay synchronized with any future added loop resources.
- `uv_loop_fork` assumes each subsystem correctly repairs itself and that forcing watcher re-registration is sufficient for residual watchers.
- Configuration support is platform-specific; unsupported options return `UV_ENOSYS`, so callers must tolerate partial capability.

## Test/build signals
- Build signals: core Unix loop file compiled broadly across supported Unix targets.
- Tests should cover repeated init/close cycles, partial-init failure cleanup, forked child loop usability, metrics-idle-time option behavior, and Linux-specific `UV_LOOP_USE_IO_URING_SQPOLL` acceptance.
