# Research: sources/cmake/Utilities/cmlibuv/src/unix/linux.c

## Purpose
Implements the Linux event-loop backend and Linux-specific platform services for libuv: epoll polling, optional `io_uring` acceleration, inotify-based fs events, high-resolution time, memory/cgroup reporting, CPU enumeration, network interface discovery, and process-title support.

## Important APIs/data structures
- Loop/backend lifecycle: `uv__platform_loop_init`, `uv__io_fork`, `uv__platform_loop_delete`, `uv__platform_invalidate_fd`, `uv__io_check_fd`, `uv__io_poll`.
- `io_uring` path: `uv__io_uring_setup`, `uv__io_uring_register`, `uv__iou_get_sqe`, `uv__iou_submit`, `uv__poll_io_uring`, `uv__iou_fs_*`, `uv__iou_fs_statx_post`.
- Fs event path: `init_inotify`, `uv__inotify_fork`, `uv__inotify_read`, `uv_fs_event_init`, `uv_fs_event_start`, `uv_fs_event_stop`, `uv__fs_event_close`.
- System metrics: `uv__hrtime`, `uv_resident_set_memory`, `uv_uptime`, `uv_cpu_info`, `uv_interface_addresses`, `uv_get_free_memory`, `uv_get_total_memory`, `uv_get_constrained_memory`, `uv_get_available_memory`, `uv__get_constrained_cpu`, `uv_loadavg`, `uv__set_process_title`.
- Key structures:
  - `uv__io_uring_*` syscall layout structs.
  - `watcher_list` and `watcher_root` for inotify watch descriptor multiplexing.
  - `uv__invalidate` for suppressing stale epoll events during close/reuse races.

## Control flow
- `uv__platform_loop_init` creates the epoll backend, initializes control/IO `io_uring` state markers, and resets inotify state.
- `uv__io_poll` is the main event-loop backend:
  - flushes `loop->watcher_queue` into `epoll_ctl` operations, optionally batched through an `io_uring` control ring;
  - blocks in `epoll_pwait`;
  - suppresses invalidated events, dispatches ready watchers, handles signal watchers last, and gives `io_uring` completion events their own processing path through `uv__poll_io_uring`.
- Linux fs operations from `fs.c` may bypass the threadpool through `uv__iou_fs_*`. Completions arrive in `uv__poll_io_uring`, which unregisters requests, handles `-EOPNOTSUPP` fallback by reposting to the fs threadpool, performs `statx` result translation, and finally invokes the original `uv_fs_t` callback.
- Inotify support maintains one `watcher_list` per inotify watch descriptor. `uv_fs_event_start` adds or reuses a kernel watch, queues the handle on that list, and `uv__inotify_read` fans a single kernel event out to all libuv handles attached to the descriptor.
- `uv__inotify_fork` rebuilds inotify state after `fork()` by stopping and restarting each fs-event handle against the new loop backend.
- System-information helpers mostly parse `/proc`, `/sys`, `sysinfo`, and cgroup files, with structured fallbacks when data is absent.

## Dependencies
- Linux kernel facilities: `epoll`, `inotify`, `io_uring`, `statx`, `getrandom`, `copy_file_range`, `/proc`, `/sys`, cgroups, `prctl`, `clock_gettime`.
- Internal loop metrics, watcher queues, fs request machinery, and stat conversion from the rest of libuv.
- Network enumeration depends on `getifaddrs` and packet-socket address structures.

## Integration points
- This file is the Linux implementation behind generic loop/time/fs-event/system-info APIs.
- Closely coupled with `fs.c`: entry points there call `uv__iou_fs_*`, while this file drives completion and fallback.
- Relies on `internal.h` feature declarations and on `loop.c` watcher bookkeeping.
- The cgroup CPU/memory helpers feed higher-level runtime heuristics that need container-aware resource limits.

## Risks
- The backend combines multiple asynchronous engines: epoll, optional `io_uring` for polling control, and optional `io_uring` for fs requests. Coordination bugs can cause missed wakeups, stale events, or double completion.
- Kernel-version gating is critical. Several `io_uring` fast paths are disabled for specific kernel ranges because of known bugs.
- Inotify watch sharing and fork reconstruction are mutation-heavy and callback-sensitive; queue iteration safety depends on the move-and-reinsert pattern staying intact.
- `/proc` and cgroup parsing assumes specific file formats. Container/runtime variants can produce edge cases, especially around cgroup v1/v2 memory and CPU limits.
- `uv_cpu_info` and interface enumeration parse heterogeneous kernel-exposed text, which is architecture- and distro-sensitive.

## Test/build signals
- Build signals: this is the largest Linux-specific Unix backend file, with syscall-number fallbacks and architecture-conditioned parsing.
- Tests should cover epoll I/O dispatch, fs request `io_uring` acceleration and fallback, inotify add/remove/fork behavior, container-aware memory and CPU limits, monotonic time, and interface enumeration.
- Regression tests are especially important for kernel-version-specific branches, `statx` translation, stale-fd invalidation, and signal watcher ordering.
