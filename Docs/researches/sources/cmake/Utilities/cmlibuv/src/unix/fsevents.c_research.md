# Research: sources/cmake/Utilities/cmlibuv/src/unix/fsevents.c

## Purpose
Provides the macOS FSEvents-backed directory watching implementation for `uv_fs_event_t`. On unsupported Apple targets it degrades to no-op helpers, while on supported macOS it bridges CoreFoundation/CoreServices callbacks back into the libuv event loop thread.

## Important APIs/data structures
- Public/internal entry points: `uv__fsevents_init`, `uv__fsevents_close`, `uv__fsevents_loop_delete`.
- Core callback chain: `uv__fsevents_event_cb`, `uv__fsevents_push_event`, `uv__fsevents_cb`.
- CF run loop coordination: `uv__fsevents_loop_init`, `uv__cf_loop_runner`, `uv__cf_loop_cb`, `uv__cf_loop_signal`, `uv__fsevents_reschedule`, `uv__fsevents_create_stream`, `uv__fsevents_destroy_stream`.
- Structures:
  - `uv__fsevents_event_t`: queued libuv-side event payload with `events` and `path`.
  - `uv__cf_loop_signal_t`: messages from the libuv loop to the CF thread.
  - `uv__cf_loop_state_t`: per-loop CF run loop, stream, mutexes, semaphores, and watched-handle queue.
- Lazy-loaded framework symbols are stored as function pointers populated by `uv__fsevents_global_init`.

## Control flow
- `uv__fsevents_init` ensures the per-loop CF thread exists, resolves the watched path to a realpath, allocates an internal `uv_async_t`, initializes per-handle mutex/queue state, inserts the handle into the CF-side watch list, and signals the CF loop to rebuild the stream.
- The CF thread (`uv__cf_loop_runner`) owns a `CFRunLoop`. Signals from the main loop are queued in `loop->cf_signals` and delivered by `uv__cf_loop_cb`.
- When watch membership changes, `uv__fsevents_reschedule` rebuilds the single shared `FSEventStreamRef` from all current watched paths.
- Native FSEvents arrive in `uv__fsevents_event_cb`, which filters by watched realpath, recursion flag, and event class, converts them into `UV_RENAME`/`UV_CHANGE`, then queues per-handle events.
- `uv__fsevents_push_event` appends queued events under the handle mutex and wakes the loop thread through `uv_async_send`.
- Back on the libuv thread, `uv__fsevents_cb` drains queued events and invokes the user `uv_fs_event_cb`.
- `uv__fsevents_close` removes the handle from the shared list, signals a reschedule, waits for the CF thread semaphore handshake, closes the async handle, drains queued events, and frees per-handle state.

## Dependencies
- Apple-only dependencies: CoreFoundation and CoreServices FSEvents APIs, loaded dynamically with `dlopen`/`dlsym`.
- Libuv dependencies: `uv_async_t`, semaphores, mutexes, queue primitives, handle lifecycle helpers.
- Uses `darwin-stub.h` and Apple availability macros for SDK targeting.

## Integration points
- Invoked indirectly from `unix/kqueue.c` `uv_fs_event_start` on macOS when the target path is a directory and the process has not crossed a fork boundary that invalidates the CF run loop strategy.
- Shares loop-level state through `uv_loop_t` fields such as `cf_state`, `cf_thread`, `cf_sem`, and `cf_signals`.
- Delivers final callbacks through standard `uv_fs_event_t->cb` in the normal libuv loop thread.

## Risks
- The implementation is multi-threaded and lock-sensitive: the CF thread, libuv loop thread, and `uv_async_t` bridge must agree on queue ownership and teardown ordering.
- A single shared stream is rebuilt whenever handles change; rebuild failures propagate synthetic errors to all watchers.
- Path filtering depends on `realpath` prefix logic and recursive flag handling; mistakes can drop valid notifications or emit too many.
- Fork interaction is fragile on macOS; companion code in `kqueue.c` intentionally abandons CF loop state after fork.
- Dynamic symbol loading means runtime failures are possible even when compilation succeeds.

## Test/build signals
- Build signals: entire functional implementation is gated behind supported macOS SDK/runtime macros; iOS and older macOS compile only stubs.
- Tests should distinguish directory watches, recursive vs non-recursive behavior, rename vs change mapping, teardown while callbacks are pending, and post-fork fallback behavior.
- Useful runtime signals: whether watch addition forces stream rescheduling successfully, and whether callback delivery stays on the libuv loop thread.
