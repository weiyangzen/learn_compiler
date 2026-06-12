# Research: sources/cmake/Utilities/cmlibuv/src/unix/signal.c

## Purpose
Implements libuv Unix signal handling by combining global process-wide signal registration with per-loop delivery over nonblocking pipes.

## Important APIs/Data Structures
- Public APIs: `uv_signal_init`, `uv_signal_start`, `uv_signal_start_oneshot`, `uv_signal_stop`.
- Internal loop/global hooks: `uv__signal_global_once_init`, `uv__signal_cleanup`, `uv__signal_loop_fork`, `uv__signal_loop_cleanup`, `uv__signal_event`.
- Global registry is an RB tree keyed by signum, one-shot flag, loop pointer, and handle address.
- `uv__signal_msg_t` carries `handle` and `signum` from async signal context into normal event-loop context.

## Control Flow
- Global init creates a tiny pipe-based lock and installs an atfork child reinit hook; the lock is acquired in signal-safe fashion with `read()`/`write()` on that pipe.
- Starting a signal watcher initializes loop-local pipes if needed, stops prior subscriptions if signum changes, blocks all signals while mutating the RB tree, registers a process-wide `sigaction` handler when needed, inserts the handle, and marks it active.
- The actual `sigaction` handler walks all matching watchers in the RB tree and writes fixed-size messages into each loop's signal pipe.
- `uv__signal_event()` drains those messages in normal loop context, invokes callbacks, tracks dispatched counts, and auto-stops one-shot watchers.
- Stopping a watcher removes it from the RB tree and may unregister the process-wide handler if no other watchers remain.

## Dependencies
- Unix signals: `sigaction`, `pthread_sigmask`, `sigfillset`, `SIG_DFL`.
- Shared libuv data structures: RB tree macros, watcher queues, loop pipe watchers.
- Pipe helpers from the Unix backend layer (`uv__make_pipe`, `uv__io_init_start`).

## Integration Points
- Used directly by public signal handles and indirectly by `process.c` on `UV_USE_SIGCHLD` platforms for child reaping.
- Depends on the chosen loop backend only through normal fd watcher semantics on `loop->signal_io_watcher`.

## Risks
- Delivery relies on small writes fitting atomically into pipes; if a loop's signal pipe fills, signals are effectively dropped for that loop.
- Signal registration is process-global, so misuse across multiple loops can create subtle ordering interactions.
- The custom pipe-based global lock is unusual but necessary for async-signal safety; any non-signal-safe changes in this path would be dangerous.

## Test/Build Signals
- The separation between async handler and loop callback is a clear signal of careful Unix signal design.
- Fork-specific reset logic and one-shot ordering rules show this file is heavily integrated with multi-loop, multi-process correctness.
- Good tests include multiple loops watching one signal, one-shot plus regular watcher combinations, and child-process fork/reinit behavior.
