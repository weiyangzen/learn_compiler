# Research: sources/cmake/Utilities/cmlibuv/src/win/async.c

## Purpose
Implements Windows `uv_async_t`, libuv’s cross-thread wakeup handle that posts a completion request into the loop’s IOCP and ensures multiple sends coalesce until the callback is drained.

## Important APIs/data structures
- `uv_async_init(uv_loop_t* loop, uv_async_t* handle, uv_async_cb async_cb)`: initializes the handle and embedded wakeup request.
- `uv_async_send(uv_async_t* handle)`: atomically marks the handle as signaled and posts completion for `handle->async_req`.
- `uv__process_async_wakeup_req(uv_loop_t* loop, uv_async_t* handle, uv_req_t* req)`: clears the sent flag and either schedules close endgame or invokes `async_cb`.
- `uv__async_close` and `uv__async_endgame`: integrate async handles into the generic close/endgame lifecycle.
- State fields: `handle->async_sent`, `handle->async_cb`, and embedded `uv_req_t async_req`.

## Control flow
Initialization uses `uv__handle_init`, zeroes `async_sent`, stores the callback, initializes `async_req` as `UV_WAKEUP`, and starts the handle so the loop counts it as active. `uv_async_send` first verifies the handle is really `UV_ASYNC` and not closing, then uses an atomic OR-style primitive to set `async_sent`. Only the transition from 0 to 1 posts an IOCP completion, which coalesces repeated sends.

When the loop dequeues the wakeup request, `uv__process_async_wakeup_req` clears `async_sent`. If the handle is closing it asks for endgame processing; otherwise it runs the user callback. Close behavior is split so a handle with no in-flight signal can move directly to endgame, while one that already posted a wakeup waits for that request to drain first.

## Dependencies
- Internal headers: `uv.h`, `internal.h`, `handle-inl.h`, `req-inl.h`.
- Windows atomic primitives: `_InterlockedOr8` on MSVC or `__sync_fetch_and_or` on GCC/Clang MinGW.
- Loop posting macro: `POST_COMPLETION_FOR_REQ`.

## Integration points
- Depends on the Windows core loop in `win/core.c` to dequeue `UV_WAKEUP` requests and route them back through `uv__process_async_wakeup_req`.
- Uses generic handle close/endgame machinery shared with other Windows handles.
- Often underpins threadpool wakeups and user-triggered cross-thread notifications.

## Risks
- `uv_async_send` relies on callers never sending to a closing or already-closed handle; this is asserted but not gracefully recovered.
- Coalescing means callback count does not equal send count; callers must treat it as an edge-triggered wakeup, not a queued message channel.
- The `handle->type` guard returns `-1` rather than a libuv error code because setting `errno` is not thread-safe in this context.

## Test/build signals
- Separate MSVC and GCC/Clang atomic implementations mean compiler-matrix coverage matters.
- Assertions around close state and type are the main debug-time misuse detection.
- Effective tests should cover send coalescing, send-during-close timing, and wakeups from non-loop threads.
