# Research: sources/cmake/Utilities/cmlibuv/src/unix/tcp.c

## Purpose
Implements Unix `uv_tcp_t` on top of the shared stream layer, covering socket creation, bind/connect/listen behavior, socket options, and socketpair helpers.

## Important APIs/Data Structures
- Public/internal APIs: `uv_tcp_init_ex`, `uv_tcp_init`, `uv__tcp_bind`, `uv__tcp_connect`, `uv_tcp_open`, `uv_tcp_getsockname`, `uv_tcp_getpeername`, `uv_tcp_close_reset`, `uv__tcp_listen`, `uv_tcp_nodelay`, `uv_tcp_keepalive_ex`, `uv_tcp_simultaneous_accepts`, `uv__tcp_close`, `uv_socketpair`.
- Helper functions `new_socket()`, `maybe_new_socket()`, `maybe_bind_socket()`, and IPv6 helpers for link-local scope IDs.
- Uses `uv_tcp_t` flags to remember deferred socket options such as NODELAY and KEEPALIVE before an fd exists.

## Control Flow
- Initialization may create the socket immediately when a domain is specified, otherwise defers socket creation until bind/connect/listen.
- Binding ensures socket-family consistency, sets `SO_REUSEADDR` and optional reuseport, optionally configures `IPV6_V6ONLY`, calls `bind`, and records delayed bind errors for some platforms.
- Connecting lazily creates a socket, fixes missing IPv6 link-local scope IDs when possible, issues `connect`, and records errors that should be surfaced on the next loop tick rather than synchronously.
- Listening ensures an appropriate socket exists and is bound, calls `listen`, installs the shared server callback, and arms `POLLIN`.
- Socket-option setters either apply immediately to an open fd or cache intent in handle flags for later `uv__stream_open()` application.

## Dependencies
- Shared stream implementation in `stream.c`.
- Unix socket APIs and option constants, plus `getifaddrs` or `uv_interface_addresses` for IPv6 scope-id discovery.
- Platform-specific keepalive option names and Solaris-specific behavior branches.

## Integration Points
- Delegates all common read/write/accept/connect completion logic to `stream.c`.
- Used by higher-level libuv networking APIs and any embedder opening or adopting TCP sockets.
- `uv_socketpair()` is also consumed by process/pipe code for stdio and IPC plumbing.

## Risks
- Error timing is intentionally normalized across platforms by using `delayed_error`, which can be surprising if callers expect immediate failure.
- Keepalive behavior varies substantially by OS, especially Solaris/illumos and pre-11.4 variants.
- The default deferred-domain initialization path means some socket-option calls merely set flags until the real socket exists.

## Test/Build Signals
- Rich platform branching around keepalive, bind errors, and IPv6 scope handling signals a portability-sensitive networking layer.
- Good tests include bind-family mismatches, delayed connect errors, close-reset semantics, deferred option application, and link-local IPv6 connects without scope IDs.
- Assertions are lighter than `stream.c` because this file mostly manages policy and socket setup rather than deep queue state.
