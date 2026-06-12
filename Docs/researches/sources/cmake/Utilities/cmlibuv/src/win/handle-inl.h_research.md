# Research: sources/cmake/Utilities/cmlibuv/src/win/handle-inl.h

## Purpose
This header defines small Windows-specific inline helpers and macros for managing libuv handle state. It centralizes active-count bookkeeping, pending-request bookkeeping, closing/endgame transitions, and safe CRT file-descriptor to OS-handle conversion.

## Important APIs/data structures
- Activity macros: `DECREASE_ACTIVE_COUNT`, `INCREASE_ACTIVE_COUNT`.
- Pending-request macro: `DECREASE_PENDING_REQ_COUNT`.
- Closing/close macros: `uv__handle_closing`, `uv__handle_close`.
- Endgame helper: `uv__want_endgame`.
- CRT wrapper: `uv__get_osfhandle`.
- Core fields touched on `uv_handle_t` and derived handles: `activecnt`, `reqs_pending`, `flags`, `handle_queue`, `close_cb`, `endgame_next`.

## Control flow
- `INCREASE_ACTIVE_COUNT` increments `activecnt` and starts the handle when it transitions from inactive to active.
- `DECREASE_ACTIVE_COUNT` decrements `activecnt` and stops the handle when the count reaches zero and the handle is not closing.
- `DECREASE_PENDING_REQ_COUNT` decrements outstanding request count and queues endgame if the handle is already closing and no requests remain.
- `uv__handle_closing` marks a handle as closing, ensures it is counted as active/ref'd if needed so close completion is observable, and clears `UV_HANDLE_ACTIVE`.
- `uv__handle_close` removes the handle from queues, removes active-handle accounting, marks it closed, and invokes the user close callback if present.
- `uv__want_endgame` pushes a handle onto `loop->endgame_handles` exactly once.
- `uv__get_osfhandle` wraps `_get_osfhandle` with CRT-assert suppression in debug builds so invalid file descriptors do not abort the process during handle probing.

## Dependencies
- `uv.h` and `internal.h` for handle types, loop structure, flags, and queue helpers.
- CRT `<io.h>` for `_get_osfhandle`.
- Debug-assert suppression macros from `internal.h`: `UV_BEGIN_DISABLE_CRT_ASSERT` and `UV_END_DISABLE_CRT_ASSERT`.

## Integration points
- `handle.c`, `pipe.c`, `poll.c`, and other Windows backends use these macros to keep state transitions consistent.
- Endgame scheduling ties directly into the loop's deferred close processing.
- The `_get_osfhandle` wrapper is reused anywhere Windows code must inspect or derive a native handle from a CRT fd, such as `uv_guess_handle`, `uv_poll_init`, and stdio handling.

## Risks
- These are macros, not typed functions, so they rely on caller scope and variables such as `loop` being present where required.
- Incorrect use can desynchronize active counts or pending request counts, which would affect loop liveness or leak closing handles.
- `uv__handle_close` invokes user callbacks inline in the close path, so callers must ensure internal state is already consistent before expansion.
- The debug-only CRT assert suppression is platform/toolchain-sensitive; any mismatch with CRT behavior would affect invalid-fd probing.

## Test/build signals
- This header is foundational for Windows handle lifecycle behavior, so many higher-level close/read/write tests implicitly validate it.
- The explicit assertions on counts and flags indicate debug builds are expected to catch lifecycle misuse during development.
- Any Windows build exercising `uv_guess_handle`, `uv_close`, or async close-on-pending-request flows depends on these helpers compiling and behaving consistently.
