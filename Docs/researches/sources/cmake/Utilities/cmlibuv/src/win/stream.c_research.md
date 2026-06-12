# Research: sources/cmake/Utilities/cmlibuv/src/win/stream.c

## Purpose
This file is the Windows stream dispatcher layer. It exposes generic stream entry points such as listen, accept, read, write, try-write, shutdown, and readability/writability queries, then routes each call to the correct backend implementation based on `uv_stream_t->type`.

## Important APIs/data structures
- Public/generic operations: `uv_listen`, `uv_accept`, `uv_read_stop`, `uv_write`, `uv_write2`, `uv_try_write`, `uv_try_write2`, `uv_shutdown`, `uv_is_readable`, `uv_is_writable`, `uv_stream_set_blocking`.
- Internal dispatcher: `uv__read_start()`.
- `uv__check_before_write()`: validates buffer count and writable state before write submission.
- Stream subtypes handled here: `UV_TCP`, `UV_NAMED_PIPE`, and `UV_TTY`.

## Control flow
- Each top-level function validates a small amount of generic state, then switches on `stream->type` to call the backend-specific function.
- `uv_write()` and `uv_write2()` first run `uv__check_before_write()` and then route to TCP, pipe, or TTY write implementations, translating system errors on the way out.
- `uv_shutdown()` sets up the shutdown request, clears the writable flag, registers pending-handle bookkeeping, and either triggers pipe-specific shutdown immediately or inserts a generic pending request when there are no outstanding writes.
- `uv_read_stop()` is slightly asymmetric: TTY has an explicit stop function, pipe delegates to pipe code, and TCP just clears reading flags and active-count state.

## Dependencies
- Backend implementations declared elsewhere: `uv__tcp_*`, `uv__pipe_*`, and `uv__tty_*`.
- Shared internal helpers from `handle-inl.h` and `req-inl.h`.
- Error-translation helpers `uv_translate_sys_error()` and `uv_translate_write_sys_error()`.

## Integration points
- This file is the type-erased entry layer between public libuv stream APIs and Windows-specific transport backends.
- Shutdown bookkeeping here is consumed later by backend completion code, which checks `stream.conn.shutdown_req` and `write_reqs_pending` to know when to complete shutdown callbacks.
- `uv_stream_set_blocking()` exposes a Windows-specific named-pipe write mode toggle through the generic stream interface.

## Risks
- The backend switch statements use `assert(0)` for unexpected types, so misuse tends to crash debug builds rather than degrade gracefully.
- Generic shutdown/write bookkeeping must stay aligned with backend completion behavior; mismatches can leave active counts or shutdown callbacks stuck.
- `uv_try_write()` semantics vary by backend, with pipes always returning `UV_EAGAIN`, so callers cannot assume uniform behavior across stream types.

## Test/build signals
- Build signal: depends on all stream backends being present and declaring the expected internal symbols.
- Good coverage includes TCP/pipe/TTY routing, write validation, shutdown completion ordering, and `uv_try_write` behavior across transport types.
