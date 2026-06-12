# Research: sources/cmake/Utilities/cmlibuv/src/win/tcp.c

## Purpose
This file implements the Windows TCP backend for libuv, including socket initialization, bind/listen/accept, connect, read/write, shutdown, socket sharing/import-export, close/reset, option management, and a Windows socketpair helper.

## Important APIs/data structures
- `uv_tcp_t`: wraps the Windows socket plus server-side accept state, client-side connect state, read request, write queue accounting, delayed errors, and backend flags.
- `uv_simultaneous_server_accepts`: default accept concurrency for `AcceptEx`.
- Core helpers: `uv__tcp_set_socket()`, `uv__tcp_try_bind()`, `uv__tcp_try_connect()`, `uv__tcp_queue_accept()`, `uv__tcp_queue_read()`, `uv__tcp_try_cancel_reqs()`.
- Public/internal entry points: `uv_tcp_init_ex`, `uv_tcp_init`, `uv__tcp_bind`, `uv__tcp_connect`, `uv__tcp_listen`, `uv__tcp_accept`, `uv__tcp_read_start`, `uv__tcp_write`, `uv__tcp_try_write`, `uv_tcp_open`, `uv__tcp_close`, `uv_tcp_nodelay`, `uv_tcp_keepalive_ex`, `uv_tcp_simultaneous_accepts`, `uv_socketpair`.
- Completion handlers: `uv__process_tcp_read_req`, `uv__process_tcp_write_req`, `uv__process_tcp_accept_req`, `uv__process_tcp_connect_req`, `uv__process_tcp_shutdown_req`.

## Control flow
- Initialization starts in `uv_tcp_init_ex()`, which calls `uv__stream_init()`, zeros transport-specific state, and optionally creates an initial socket before associating it with the loop IOCP via `uv__tcp_set_socket()`.
- `uv__tcp_set_socket()` makes the socket nonblocking and non-inheritable, binds it to the IOCP, optionally enables synchronous completion bypass, and reapplies deferred `TCP_NODELAY`/keepalive configuration.
- Server path: `uv__tcp_listen()` binds if needed, loads `AcceptEx`, calls `listen()`, allocates accept request slots, and queues one or many pending accepts. When accept completions arrive, `uv__process_tcp_accept_req()` either reports a connection callback or retries the accept.
- `uv__tcp_accept()` transfers an accepted socket into a client `uv_tcp_t`, marks it connected/readable/writable, and re-queues the accept request unless close/single-accept transition logic prevents it.
- Client path: `uv__tcp_try_connect()` binds if needed, resolves unspecified destinations to localhost when appropriate, optionally tweaks initial retransmission behavior for loopback on modern Windows, submits `ConnectEx`, and arranges completion either through IOCP or synthetic pending insertion. `uv__process_tcp_connect_req()` finalizes the connection and invokes the user callback.
- Read path: `uv__tcp_read_start()` marks reading active and queues an overlapped or emulated read. `uv__process_tcp_read_req()` handles error translation, EOF detection, callback invocation, and a bounded burst of synchronous `WSARecv` reads before re-arming.
- Write path: `uv__tcp_write()` submits `WSASend`, tracks queued bytes and pending writes, and for emulated IOCP registers a wait on the event HANDLE. `uv__process_tcp_write_req()` decrements queue accounting, closes wait/event handles, invokes the write callback, and triggers deferred shutdown if this was the last pending write.
- Close path: `uv__tcp_close()` stops listening/reading, attempts to cancel outstanding overlapped I/O, delays `closesocket()` when pending writes still exist to avoid an avoidable RST, and schedules endgame once pending requests drain.

## Dependencies
- Shared stream/request/handle helpers from `stream-inl.h`, `req-inl.h`, and `handle-inl.h`.
- Windows networking APIs: `WSASend`, `WSARecv`, `AcceptEx`, `ConnectEx`, `CreateIoCompletionPort`, `SetFileCompletionNotificationModes`, `CancelIoEx`, `WSAIoctl`, `setsockopt`, `shutdown`, `listen`, `bind`, `connect`.
- External/internal globals such as `uv_tcp_non_ifs_lsp_ipv4/ipv6`, `pRtlGetVersion`, and address constants like `uv_addr_ip4_any_`.

## Integration points
- Serves as the backend implementation selected by `stream.c` for `UV_TCP`.
- Uses the request-status macros from `req-inl.h` and depends on loop-side completion dispatch for read/write/connect/accept/shutdown requests.
- Socket sharing helpers `uv__tcp_xfer_export()` and `uv__tcp_xfer_import()` integrate with libuv IPC/named-pipe transfer code.
- Keepalive and nodelay options must remain consistent with higher-level user configuration even when sockets are created lazily or imported.

## Risks
- The file handles multiple Windows I/O modes: normal IOCP, emulated IOCP for imported sockets, and synchronous-bypass completion. State bugs across those branches are easy to introduce.
- `delayed_error` is used to normalize Windows connect/listen behavior to Unix-like semantics; mishandling it can shift failures to the wrong phase.
- Canceling pending I/O on close is best effort, especially when LSPs are involved or only `CancelIo` granularity is available for writes.
- Accept-concurrency transitions (`uv_tcp_simultaneous_accepts`) have nontrivial state machines and only support many-to-one direction changes.

## Test/build signals
- Build signals: heavy dependence on Windows socket extensions and SDK constants such as `TCP_KEEPIDLE`, `SIO_TCP_INITIAL_RTO`, and `AcceptEx`/`ConnectEx` lookup helpers.
- High-value tests cover connect failures vs delayed errors, loopback fast-fail behavior, accept backlog handling, close-with-pending-write behavior, keepalive version fallbacks, imported/shared sockets, and `uv_socketpair`.
