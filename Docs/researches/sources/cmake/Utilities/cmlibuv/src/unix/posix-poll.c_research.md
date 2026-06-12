# Research: sources/cmake/Utilities/cmlibuv/src/unix/posix-poll.c

## Purpose
Provides a portable event-loop backend built directly on `poll(2)` for Unix targets that do not use epoll, kqueue, or event ports.

## Important APIs/Data Structures
- Backend lifecycle hooks: `uv__platform_loop_init()`, `uv__platform_loop_delete()`, `uv__io_fork()`.
- Poll-set management helpers: `uv__pollfds_maybe_resize()`, `uv__pollfds_add()`, `uv__pollfds_del()`, `uv__platform_invalidate_fd()`, `uv__io_check_fd()`.
- Core dispatcher: `uv__io_poll()`, which uses loop fields `poll_fds`, `poll_fds_used`, `poll_fds_size`, and `poll_fds_iterating`.

## Control Flow
- Loop init zeroes poll-array state; fork resets by freeing and rebuilding the array.
- Before each poll cycle, queued watchers are drained from `loop->watcher_queue` into the local `pollfd` array and their pending events become active events.
- `uv__io_poll()` optionally blocks `SIGPROF`, handles metrics idle-time mode, repeatedly calls `poll()`, filters returned events against watcher interests, defers signal watcher delivery until the end, and updates dynamic timeout accounting after `EINTR` or spurious wakeups.
- Invalidated fds are either marked `-1` during iteration or physically removed afterward.

## Dependencies
- Standard `poll(2)` plus libuv loop internals, watcher queues, metrics hooks, and signal-delivery helper `uv__signal_event()`.
- Allocation helpers `uv__reallocf` and `uv__free`.

## Integration Points
- Acts as the concrete implementation behind generic watcher operations used by streams, polls, signals, and timers on platforms selecting this backend.
- Cooperates with `poll.c` and `stream.c` through shared `uv__io_t` watcher state.

## Risks
- `pollfd` storage is resized with `abort()` on allocation failure, so backend memory exhaustion is fatal.
- Level-triggered semantics plus dynamic watcher mutation require careful invalidation logic; subtle ordering bugs could skip or duplicate events.
- Timeout recalculation depends on loop time updates happening correctly in the broader event loop.

## Test/Build Signals
- The file has many assertions around watcher ownership and queue state, reflecting how central it is to loop correctness.
- Signal deferral and metrics bookkeeping show this backend is intended to behave like more specialized backends from the shared loop's perspective.
- Validation should exercise fd insertion/removal while iterating, `EINTR` handling, and no-fd fast exits.
