# Research: sources/cmake/Utilities/cmlibuv/src/win/signal.c

## Purpose
This file implements Windows console-signal support for libuv. It translates console control events into libuv signal watchers, manages watcher registration in a red-black tree, and delivers signal callbacks onto the owning loop thread through posted completion requests.

## Important APIs/data structures
- `uv_signal_t`: per-watcher state holding `signum`, `pending_signum`, callback, flags, loop pointer, and embedded `signal_req`.
- `uv__signal_tree`: RB tree keyed by `(signum, loop pointer, handle pointer)` so watchers for the same signal are grouped.
- `uv__signal_lock`: critical section protecting global watcher registration and dispatch.
- `uv__signal_control_handler()`: Windows console control handler registered with `SetConsoleCtrlHandler`.
- `uv__signal_dispatch()`: central fan-out routine that posts completions to every matching watcher.

## Control flow
- `uv__signals_init()` initializes the global lock and registers the process-wide console control handler.
- `uv_signal_init()` prepares a `UV_SIGNAL` handle and initializes its `signal_req`.
- `uv_signal_start()` and `uv_signal_start_oneshot()` delegate to `uv__signal_start()`, which validates `signum`, stops prior registrations if necessary, inserts the watcher into the RB tree, records callback/oneshot state, and marks the handle active.
- When Windows delivers `CTRL_C_EVENT`, `CTRL_BREAK_EVENT`, or `CTRL_CLOSE_EVENT`, `uv__signal_control_handler()` maps those events to `SIGINT`, `SIGBREAK`, or `SIGHUP` and calls `uv__signal_dispatch()`.
- `uv__signal_dispatch()` walks the RB tree range for the target signum, atomically stores `pending_signum`, posts a completion only on the first pending signal, and marks oneshot watchers as dispatched.
- On the loop thread, `uv__process_signal_req()` drains `pending_signum`, verifies the watcher still matches the signal, invokes `signal_cb`, stops oneshot handlers, and queues endgame if the handle is closing.
- `uv_signal_stop()` removes the watcher from the RB tree, clears `signum`, and stops the handle.

## Dependencies
- Internal libuv handle/request support from `handle-inl.h` and `req-inl.h`.
- RB tree macros from the platform support headers.
- Windows console control APIs and atomic primitives such as `InterlockedExchange`.

## Integration points
- Couples Windows console events with the generic libuv signal API exposed to consumers.
- Relies on loop completion processing to dispatch `UV_SIGNAL_REQ` through `uv__process_signal_req()`.
- `uv__signal_dispatch(SIGWINCH)` is also used by the TTY resize logic in `tty.c`, so this file is the shared signal-delivery path for terminal resize notifications too.

## Risks
- Windows signal coverage is intentionally limited to console-related events; it does not provide full POSIX signal semantics.
- `CTRL_CLOSE_EVENT` handling sleeps indefinitely after dispatch to give the loop time to run callbacks, which is pragmatic but unusual and timing-sensitive.
- Global process-wide state means misuse across many loops can create subtle ordering and shutdown interactions.

## Test/build signals
- Build signals: depends on RB tree support, Windows console APIs, and libuv request posting.
- Good tests include multiple watchers on the same signal across loops, oneshot behavior, stop/restart races while a request is pending, and SIGWINCH delivery through the TTY subsystem.
