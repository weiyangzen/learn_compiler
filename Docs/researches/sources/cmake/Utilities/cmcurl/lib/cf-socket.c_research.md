# Research: sources/cmake/Utilities/cmcurl/lib/cf-socket.c

## Purpose
Implements the concrete socket-level connection filters for TCP, UDP, UNIX-domain sockets, and listening TCP accept sockets. This is the lowest transport layer that opens, configures, connects, accepts, sends, receives, and reports socket-level details into the cfilter framework.

## Important APIs/Data Structures
- Socket utility APIs: `Curl_socket_addr_from_ai()`, `Curl_socket_open()`, `Curl_socket_close()`, and `Curl_parse_interface()`.
- `struct Curl_sockaddr_ex` is filled and consumed here as the transport-neutral address container shared with callbacks and filters.
- `struct cf_socket_ctx` tracks one live socket filter: target address, actual socket, IP quadruple, connect timestamps, first-byte timing, OS error, listening/accepted state, and active flag.
- Filter types exported by the file are `Curl_cft_tcp`, `Curl_cft_udp`, `Curl_cft_unix`, and `Curl_cft_tcp_accept`.
- Creation helpers `Curl_cf_tcp_create()`, `Curl_cf_udp_create()`, `Curl_cf_unix_create()`, and `Curl_conn_tcp_listen_set()` are the public entry points other layers use.

## Control Flow
- Address preparation begins in `Curl_socket_addr_from_ai()`, which maps `Curl_addrinfo` into `Curl_sockaddr_ex` plus socket/protocol values derived from transport.
- `socket_open()` and `Curl_socket_open()` create the underlying OS socket, honor `fopensocket`, set `SO_NOSIGPIPE`/`FD_CLOEXEC`, and apply IPv6 scope IDs.
- `bindlocal()` handles optional interface/host/local-port binding before connect.
- `cf_socket_open()` is the filter-level open path: it opens the socket, sets nonblocking mode and socket options, binds locally when configured, then prepares connect state.
- `do_connect()` and transport-specific wrappers such as `cf_tcp_connect()` or `cf_udp_connect()` drive non-blocking `connect()` or equivalent readiness logic, using `verifyconnect()` and `socket_connect_result()` to classify outcomes.
- Send/receive hooks (`cf_socket_send()` and `cf_socket_recv()`) implement low-level I/O, track first-byte timing, and include debug-build fault injection knobs for partial/blocking behavior.
- Query and control hooks publish socket descriptor, remote/local IP info, transport type, connect/appconnect timers, remote address, and support activation via `CF_CTRL_CONN_INFO_UPDATE`.
- The TCP accept path uses `Curl_conn_tcp_listen_set()` to install a listening socket filter and `cf_tcp_accept_connect()` to accept inbound connections with timeout handling.

## Dependencies
- Uses connection-filter abstractions from `cfilters.h` and timing helpers from `connect.h`/`progress.h`.
- Depends on `conncache.h`, `multihandle.h`, and `multiif.h` for socket lifecycle and multi integration.
- Pulls in OS helpers and portability wrappers from many `curlx/*` headers, Windows helpers, `if2ip.h`, and nonblocking support.
- QUIC-related UDP socket tuning uses `vquic`-adjacent configuration through transport type and Linux-specific socket options.

## Integration Points
- Acts as the transport factory target for `cf-ip-happy.c`.
- Updates `conn->sock[sockindex]`, `conn->send/recv[sockindex]`, and connection IP metadata when activated.
- Exposes `Curl_cf_socket_peek()` so higher layers can inspect the underlying socket and remote address if the active filter is socket-backed.
- Cooperates with callback-based socket open/close hooks and with local bind options like `CURLOPT_INTERFACE` / `CURLOPT_LOCALPORT`.

## Risks
- This file is highly platform-dependent; socket-option branches and Windows/Unix differences create a large regression surface.
- Binding and callback paths can mutate the chosen address before connect, so callers must not assume DNS address and actual connected address always match.
- The socket filter both owns OS descriptors and propagates metadata upward; errors in `cf_socket_active()` or close paths can desynchronize filter state from `connectdata`.
- Debug fault-injection environment variables intentionally perturb I/O behavior; forgetting those in a test environment could create confusing symptoms.

## Test/Build Signals
- Conditional compilation is extensive: TCP keepalive variants, `USE_WINSOCK`, `USE_UNIX_SOCKETS`, QUIC/Linux UDP tuning, `USE_SO_NOSIGPIPE`, and many platform socket features.
- Debug-build hooks include `CURL_DBG_SOCK_FAIL_IPV6`, `CURL_DBG_SOCK_WBLOCK`, `CURL_DBG_SOCK_WPARTIAL`, `CURL_DBG_SOCK_RBLOCK`, and `CURL_DBG_SOCK_RMAX`.
- No direct `UNITTEST` marker appears in this file, so verification relies on integration tests, platform builds, and runtime traces around connect/send/recv/accept.
