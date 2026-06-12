# Research: sources/cmake/Utilities/cmlibuv/src/unix/core.c

## Purpose
This is the central Unix event-loop and OS-utility implementation for libuv. It coordinates handle close semantics, loop execution, watcher bookkeeping, I/O dispatch, fd utilities, environment/process helpers, resource queries, priority APIs, and path-search logic.

## Important APIs/Data Structures
- Event-loop lifecycle and dispatch: `uv_run()`, `uv_backend_timeout()`, `uv_loop_alive()`, `uv__make_close_pending()`, `uv__run_closing_handles()`, `uv__io_init()`, `uv__io_start()`, `uv__io_stop()`, `uv__io_close()`, `uv__io_cb()`, `uv__io_poll_prepare()`, and `uv__io_poll_check()`.
- Handle utilities: `uv_close()`, `uv_is_closing()`, `uv_is_active()`, `uv_backend_fd()`, `uv_fileno()`, and `uv__socket_sockopt()`.
- FD/system helpers: `uv__socket()`, `uv__accept()`, `uv__close_*()`, `uv__nonblock_*()`, `uv__cloexec()`, `uv__recvmsg()`, `uv__open_cloexec()`, `uv__dup2_cloexec()`, `uv__slurp()`.
- OS/process helpers: `uv_cwd()`, `uv_chdir()`, `uv_disable_stdio_inheritance()`, `uv_os_homedir()`, `uv_os_tmpdir()`, `uv_os_getenv()`, `uv_os_setenv()`, `uv_os_unsetenv()`, `uv_os_environ()`, `uv_os_gethostname()`, `uv_os_getpid()`, `uv_os_getppid()`, `uv_os_uname()`, `uv_gettimeofday()`, `uv_sleep()`.
- Resource and scheduling helpers: `uv_getrusage()`, `uv_getrusage_thread()`, `uv_os_getpriority()`, `uv_os_setpriority()`, `uv_thread_getpriority()`, `uv_thread_setpriority()`, and `uv_available_parallelism()`.
- Search/tokenization helpers: `uv__search_path()` relies on `uv__strtok()`.

## Control Flow
- `uv_run()` is the core loop: it optionally runs timers before entering, then cycles through pending callbacks, idle/prepare watchers, backend polling, bounded pending re-drains, idle-time metrics updates, check watchers, closing handles, and timers until the loop is no longer alive or the requested mode exits.
- `uv_close()` marks a handle closing, dispatches type-specific close logic, and either queues final close completion immediately or defers it for handles like `UV_FS_POLL` and some FS-event backends.
- Watcher management uses `maybe_resize()` plus intrusive queues to stage fd-interest changes, then platform backends consume those staged changes during polling.
- Many helper APIs follow a common pattern of validating pointers, performing one platform call, translating `errno` into libuv error codes, and normalizing buffer-size semantics with `UV_ENOBUFS`.
- `uv__search_path()` implements executable lookup by resolving absolute/relative paths directly or tokenizing `PATH` and checking `realpath()` plus execute permission.

## Dependencies
- Internal headers: `uv.h`, `internal.h`, `strtok.h`.
- Platform-specific system headers for sockets, files, passwd/group lookup, uname, time, schedulers, cpusets, Mach thread info, and more.
- Many functions delegate to platform files such as `async.c`, `timer.c`, `aix.c`, `darwin.c`, `freebsd.c`, stream/udp/poll backends, and signal/process subsystems.

## Integration Points
- Almost every Unix libuv subsystem plugs into this file through `uv_run()`, `uv_close()`, or `uv__io_cb()` dispatch.
- `threadpool.c` reports completions back into the event loop through `wq_async`, which is drained under the control-flow framework here.
- Platform backend files implement `uv__platform_loop_*`, `uv__hrtime()`, `uv__platform_invalidate_fd()`, and other hooks that this generic core calls.
- Utility APIs exposed to applications, such as cwd/env/uname/priority calls, are mostly implemented directly here.

## Risks
- This file concentrates many invariants: watcher queues, close sequencing, timer ordering, metrics, and fd lifecycle. Small regressions can destabilize unrelated features.
- Several helpers have platform-specific fallback branches with subtly different semantics, especially around close-on-exec, thread priority, parallelism detection, and recvmsg ancillary-fd handling.
- The event loop depends on staged watcher updates and separate pending queues; misuse can lead to starvation or missed events.

## Test/Build Signals
- The file has extensive per-platform ifdefs, so broad Unix build coverage matters.
- Assertions and explicit error normalization show that libuv expects this file to preserve strong API contracts even when OS behavior is inconsistent.
- Presence of `CMAKE_BOOTSTRAP` guards around thread-priority APIs shows that some features are deliberately omitted in bootstrap builds.
