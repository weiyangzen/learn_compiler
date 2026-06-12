# Research: sources/cmake/Utilities/cmlibuv/src/unix/poll.c

## Purpose
Implements the public `uv_poll_t` handle on Unix by translating libuv poll requests into the loop's lower-level watcher backend.

## Important APIs/Data Structures
- Public entry points: `uv_poll_init()`, `uv_poll_init_socket()`, `uv_poll_start()`, `uv_poll_stop()`.
- Internal callbacks/helpers: `uv__poll_io()`, `uv__poll_stop()`, `uv__poll_close()`.
- Uses `uv_poll_t.io_watcher` and shared loop watcher tables to bind one arbitrary fd to poll-style readiness callbacks.

## Control Flow
- Initialization rejects duplicate fd usage, validates backend support with `uv__io_check_fd()`, forces nonblocking mode, then initializes a handle plus watcher.
- `uv_poll_start()` verifies requested event bits, ensures ownership of the fd in the watcher table, stops previous polling, maps libuv event flags to backend `POLL*` bits, and arms the watcher.
- When the backend fires, `uv__poll_io()` converts kernel event bits back to libuv flags, special-cases `POLLERR` to report `UV_EBADF` for invalid descriptors, and invokes `poll_cb`.

## Dependencies
- Shared loop/watcher helpers: `uv__io_start`, `uv__io_stop`, `uv__io_init`, `uv__handle_init`, `uv__handle_start`, `uv__handle_stop`, `uv__platform_invalidate_fd`.
- Unix nonblocking helpers and `poll` constants.

## Integration Points
- Sits above backend implementations such as `posix-poll.c`, `sunos.c`, `openbsd`/kqueue paths, and `os390.c`; it does not care which polling backend the loop uses.
- Exposes `uv_poll_t` to embedders that need readiness notifications for foreign fds not modeled as libuv streams.

## Risks
- `POLLERR` handling intentionally treats some cases as bad-fd shutdown, which may hide more nuanced backend-specific error states.
- Reusing an fd already watched by a different handle returns `UV_EEXIST`, so fd ownership discipline is strict.
- Users must tolerate edge cases around sysfs or prioritized events because `POLLPRI` and `POLLERR` semantics differ by kernel object type.

## Test/Build Signals
- Assertions validate event masks and non-closing state, indicating this API is expected to be called from disciplined libuv control flow.
- Successful use depends on the platform backend honoring `uv__io_check_fd()` and `uv__platform_invalidate_fd()`.
- Useful tests include duplicate-fd rejection, start/stop reconfiguration, and callback behavior for `UV_PRIORITIZED` and disconnect events.
