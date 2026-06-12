# Research: sources/cmake/Utilities/cmlibuv/src/win/stream-inl.h

## Purpose
This header provides small shared initialization helpers for Windows stream-like handles. It centralizes common `uv_stream_t` setup so TCP, TTY, and named-pipe backends start from the same base state.

## Important APIs/data structures
- `uv__stream_init(uv_loop_t* loop, uv_stream_t* handle, uv_handle_type type)`: initializes generic stream fields and the embedded `read_req`.
- `uv__connection_init(uv_stream_t* handle)`: marks a stream as a connected endpoint via `UV_HANDLE_CONNECTION`.
- `uv_stream_t` fields touched here include `write_queue_size`, `activecnt`, `stream.conn.shutdown_req`, `stream.conn.write_reqs_pending`, and `read_req`.

## Control flow
- Callers invoke `uv__stream_init()` during backend-specific init functions such as `uv_tcp_init_ex()` and `uv_tty_init()`.
- For accepted or connected endpoints, callers later invoke `uv__connection_init()` to switch semantics from passive/listener state to connected stream state.

## Dependencies
- Includes `uv.h`, `internal.h`, `handle-inl.h`, and `req-inl.h`.
- Uses `uv__handle_init()` and `UV_REQ_INIT()` from the internal handle/request layers.

## Integration points
- Forms the common substrate for the Windows stream API dispatcher in `stream.c` and for backend implementations in TCP, TTY, and named-pipe code.
- The `read_req` initialized here is the overlapped request later reused by backend-specific read paths.

## Risks
- Because this is inline shared initialization, any field added to `uv_stream_t` that needs a deterministic default must be reflected here or by every caller.
- Incorrect assumptions about whether a handle is already a connection vs just a stream can cause shutdown and read/write bookkeeping bugs later.

## Test/build signals
- Build signal: small but central header touched by multiple Windows transports.
- Regression tests for stream initialization usually show up indirectly as TCP/pipe/TTY lifecycle failures rather than through dedicated tests for this header.
