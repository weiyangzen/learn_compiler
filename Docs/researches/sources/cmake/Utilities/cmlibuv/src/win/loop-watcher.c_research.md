# Research: sources/cmake/Utilities/cmlibuv/src/win/loop-watcher.c

## Purpose
This file implements the Windows versions of libuv loop watcher handles: `prepare`, `check`, and `idle`. It uses a macro-generated pattern to provide init/start/stop/invoke behavior and a shared endgame close path for these lightweight loop-local watchers.

## Important APIs/data structures
- Public/generated APIs: `uv_prepare_init/start/stop`, `uv_check_init/start/stop`, `uv_idle_init/start/stop`.
- Invocation helpers: `uv__prepare_invoke`, `uv__check_invoke`, `uv__idle_invoke`.
- Close helper: `uv__loop_watcher_endgame`.
- Loop-linked-list fields referenced through macro expansion: `loop->prepare_handles`, `loop->check_handles`, `loop->idle_handles`, plus `next_*_handle` iterators and per-handle `*_next`, `*_prev`, and callback fields.

## Control flow
- `uv__loop_watcher_endgame` finalizes close for loop watcher handles by marking them closed and delegating to `uv__handle_close` once the handle is already in closing state.
- The `UV_LOOP_WATCHER_DEFINE` macro generates a consistent implementation for each watcher type.
- `*_init` initializes a handle with the proper libuv type.
- `*_start` validates the callback, inserts the handle at the head of the loop-maintained linked list, records the callback, and marks the handle active.
- `*_stop` removes the handle from the linked list, updates the loop iterator if the current invocation pass is traversing that handle, and marks the handle inactive.
- `uv__*_invoke` iterates the current linked list through the loop's `next_*_handle` cursor and invokes each registered callback once per pass.

## Dependencies
- `uv.h` for public watcher types and callbacks.
- `internal.h` for the endgame declaration surface.
- `handle-inl.h` for `uv__handle_close`.
- Generic handle helpers such as `uv__handle_init`, `uv__handle_start`, `uv__handle_stop`, and `uv__is_active`.

## Integration points
- The event loop calls `uv__prepare_invoke`, `uv__check_invoke`, and `uv__idle_invoke` at specific phases of each loop iteration.
- `uv_close` in `handle.c` stops these watcher types and queues them for endgame, which is completed here.
- The linked-list fields manipulated here live inside `uv_loop_t` and the watcher handle types defined by libuv.

## Risks
- The code relies on intrusive linked lists and loop-local iterator state, so stop/close during callback execution is a correctness-sensitive path.
- The macro-generated pattern reduces duplication but can hide subtle differences if one watcher type ever needs behavior that diverges from the others.
- There is no explicit synchronization; these watchers assume single-threaded loop ownership.

## Test/build signals
- Tests for prepare/check/idle ordering, reentrancy, and stop-during-callback behavior directly validate this file.
- The iterator maintenance in `*_stop` is a specific regression target because removal during active traversal is explicitly supported here.
- Successful builds depend on `uv_loop_t` and watcher handle structures exposing the expected linked-list fields used by the macro expansion.
