# Research: sources/cmake/Utilities/cmcurl/lib/cf-socket.h

## Purpose
Declares the socket-oriented APIs and filter constructors that provide the concrete transport layer for cmcurl connection filters.

## Important APIs/Data Structures
- `struct Curl_sockaddr_ex` extends the public `curl_sockaddr` idea with storage large enough for protocol-specific address structs.
- Socket helpers: `Curl_parse_interface()`, `Curl_socket_addr_from_ai()`, `Curl_socket_open()`, `Curl_socket_close()`, and optionally `Curl_sock_nosigpipe()`.
- Filter constructors: `Curl_cf_tcp_create()`, `Curl_cf_udp_create()`, `Curl_cf_unix_create()`.
- Accept/listen helpers: `Curl_conn_tcp_listen_set()` and `Curl_conn_is_tcp_listen()`.
- Inspection helper: `Curl_cf_socket_peek()` exposes the socket descriptor, remote address, and IP quadruple.
- Exported cfilter types: `Curl_cft_tcp`, `Curl_cft_udp`, `Curl_cft_unix`, `Curl_cft_tcp_accept`.

## Control Flow
- The header itself has no executable control flow.
- It defines the creation and lifecycle entry points used by Happy Eyeballs and generic connection setup to build socket-backed subchains.
- It also defines the post-creation inspection hooks used by higher layers to query active socket details.

## Dependencies
- Includes `curl_setup.h` and `sockaddr.h`.
- Uses forward declarations for address info, cfilters, connection state, and IP metadata types to avoid exposing implementation internals.

## Integration Points
- `cf-ip-happy.h` factories are implemented using the constructor declarations here.
- `cfilters.c` and higher connection code can use `Curl_cf_socket_peek()` and listen helpers to reason about active sockets.
- Publicly describes the contract for transport-specific cfilters that ultimately back TLS, proxy, and protocol filters.

## Risks
- The semantics around “create but not yet active” are important: creators must not prematurely mutate global connection state, because Happy Eyeballs may discard non-winning attempts.
- `Curl_sockaddr_ex` layout is shared with socket callbacks, so ABI or size mistakes would break callback interoperability.

## Test/Build Signals
- Many declarations are build-conditional in effect because their implementations depend on feature macros such as `USE_UNIX_SOCKETS`.
- Good validation signals are successful cross-platform compilation and integration tests that exercise socket open/close, connect, and listen flows through the cfilter stack.
