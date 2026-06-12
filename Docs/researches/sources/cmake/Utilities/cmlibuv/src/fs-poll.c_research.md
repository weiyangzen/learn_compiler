# Research: sources/cmake/Utilities/cmlibuv/src/fs-poll.c

## Purpose
This file implements `uv_fs_poll_t`, libuv’s stat-based filesystem polling watcher. It repeatedly issues `uv_fs_stat()` requests on a path, compares the resulting `uv_stat_t` snapshots, and reports changes through the user callback.

## Important APIs/Data Structures
- `struct poll_ctx` owns the active polling state: parent handle, interval, loop, callback, timer handle, in-flight `uv_fs_t`, previous stat buffer, and copied path.
- `uv_fs_poll_init()`, `uv_fs_poll_start()`, `uv_fs_poll_stop()`, and `uv_fs_poll_getpath()` are the public entry points.
- Internal callbacks `timer_cb()`, `poll_cb()`, and `timer_close_cb()` drive the lifecycle.
- `statbuf_eq()` defines which `uv_stat_t` fields constitute “no change”.
- On Windows, `uv__fs_poll_endgame()` finishes close processing through the endgame queue.

## Control Flow
- `uv_fs_poll_start()` allocates a variable-length `poll_ctx`, initializes an internal timer, and immediately queues a `uv_fs_stat()` request.
- `poll_cb()` handles completion of each stat request. It suppresses duplicate error notifications, compares previous and current stat snapshots, invokes the user callback when state changes, cleans up the FS request, and schedules the next timer firing with drift compensation.
- `timer_cb()` starts the next `uv_fs_stat()` request and records the start time so the interval can be adjusted by request latency.
- `uv_fs_poll_stop()` stops the logical handle and closes the timer if it is active; otherwise cleanup is deferred until the in-flight stat completes.
- `timer_close_cb()` unlinks and frees the current or historical `poll_ctx`, supporting start/stop cycles that overlap with async cleanup.

## Dependencies
- Public/internal headers: `uv.h`, `uv-common.h`, and either `win/internal.h` plus `win/handle-inl.h` or `unix/internal.h`.
- Runtime services: `uv_timer_*`, `uv_fs_stat()`, `uv_fs_req_cleanup()`, handle lifecycle helpers, and `uv_now()`.
- C library: `assert.h`, `stdlib.h`, `string.h`.

## Integration Points
- The file is layered on top of the timer subsystem and the generic FS request machinery rather than any platform-native notification API.
- `uv_close()` delegates `UV_FS_POLL` shutdown into `uv__fs_poll_close()` from this file.
- Event-loop close handling depends on the fact that active polling may still have an outstanding stat request, so close completion can be deferred.

## Risks
- Polling is change-detection by snapshot comparison, so fast transient changes between samples can be missed.
- `statbuf_eq()` assumes a particular set of `uv_stat_t` fields is sufficient; platform-specific stat semantics can make this noisy or incomplete.
- Allocation and path copying happen at `start()` time; extremely frequent start/stop cycles can churn heap state.
- The delayed cleanup chain through `previous` contexts is correct but subtle, especially when stop/close races with outstanding async requests.

## Test/Build Signals
- The file has explicit `_WIN32` and non-Windows branches and therefore participates in both backends.
- It uses `abort()` on impossible timer/stat scheduling failures, signaling strong assumptions that libuv internals succeed once initialized.
- Correct behavior depends on timer and FS request tests more than direct kernel notification tests.
