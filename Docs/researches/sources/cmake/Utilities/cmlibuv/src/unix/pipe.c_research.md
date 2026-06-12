# Research: sources/cmake/Utilities/cmlibuv/src/unix/pipe.c

## Purpose
Implements Unix `uv_pipe_t` over AF_UNIX stream sockets, including pathname binding, connection initiation, permission changes, and helper pipe creation.

## Important APIs/Data Structures
- Public APIs: `uv_pipe_init`, `uv_pipe_bind`, `uv_pipe_bind2`, `uv_pipe_open`, `uv_pipe_connect`, `uv_pipe_connect2`, `uv_pipe_getsockname`, `uv_pipe_getpeername`, `uv_pipe_pending_count`, `uv_pipe_pending_type`, `uv_pipe_chmod`, `uv_pipe`.
- Internal helpers: `includes_invalid_nul()`, `uv__pipe_listen()`, `uv__pipe_close()`, `uv__pipe_getsockpeername()`, `uv__make_pipe()`.
- Uses `uv_pipe_t` fields such as `pipe_fname`, `ipc`, `accepted_fd`, `queued_fds`, `connect_req`, and `delayed_error`.

## Control Flow
- Binding validates path rules, handles Linux abstract sockets specially, creates an AF_UNIX socket, binds it, then marks the handle bound and stores a copied filesystem path when applicable.
- Listening delegates to `listen(2)`, installs `UV__SERVER_IO`, and starts `POLLIN` readiness on the shared stream watcher.
- Connecting can lazily create the socket, issues `connect(2)`, stores any delayed error, initializes a connect request, and schedules completion through the normal stream writable path.
- `uv_pipe_open()` adopts an existing fd, sets nonblocking mode, infers readability/writability from `fcntl(F_GETFL)`, and then hands off to `uv__stream_open()`.
- Permission changes attempt `fchmod` first and fall back to path-based `chmod` using `getsockname`.

## Dependencies
- Shared stream layer: `uv__stream_init`, `uv__stream_open`, `uv__stream_close`, `uv__io_start`, `uv__io_cb_set`.
- Unix socket APIs: `socket`, `bind`, `listen`, `connect`, `chmod`, `fchmod`, `getsockname`, `getpeername`.

## Integration Points
- Built directly on top of `stream.c`; all read/write/shutdown behavior is inherited from the shared stream state machine.
- IPC fd passing support relies on `stream.c` queuing SCM_RIGHTS descriptors and on `uv_guess_handle()` for type recovery.
- Process spawning uses related pipe/socketpair helpers for stdio transport.

## Risks
- Path truncation is documented behavior unless `UV_PIPE_NO_TRUNCATE` is requested, so long UNIX socket paths can connect to unexpected endpoints.
- Filesystem sockets are unlinked during close; the code avoids a race by unlinking before fd close, but cross-process naming races still exist around rebinding.
- `uv_pipe_pending_instances()` is a stub on Unix, so Windows-style backlog tuning has no effect.

## Test/Build Signals
- Linux abstract namespace handling and platform-specific backlog fixes for z/OS/PASE are strong portability signals.
- Good validation includes bind/connect on pathname and abstract sockets, SCM_RIGHTS receipt via `pending_count/type`, and chmod fallback behavior.
- Assertions are lighter than in core backends because most heavy state management lives in `stream.c`.
