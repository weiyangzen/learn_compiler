# Research: sources/distcc/src/srvnet.c

## Purpose
Implements server-side socket setup and client access checks for distccd, including address binding, listen backlog configuration, and ACL evaluation.

## Important APIs/data structures
- `dcc_socket_listen()` opens and binds the listening socket, with separate RFC2553 and IPv4-only implementations.
- `dcc_listen_by_addr()` applies `SO_REUSEADDR`, binds, and calls `listen()`.
- `is_a_socket()` validates whether a file descriptor is a socket.
- `dcc_check_client()` logs the client address and checks it against a `dcc_allow_list`.

## Control flow
The RFC2553 branch resolves `listen_addr` with `getaddrinfo()`, iterates candidates, opens a socket, and delegates binding/listen setup. The legacy branch builds a `sockaddr_in` manually with `inet_aton()`. For accepted clients, `dcc_check_client()` formats the address string, appends it to the job summary, and either allows immediately (no sockaddr or no ACL) or walks the allow-list until `dcc_check_address()` returns something other than `EXIT_ACCESS_DENIED`.

## Dependencies
Depends on `netutil.h` for address-string conversion, `access.h` for ACL matching, daemon options from `dopt.h`, and logging/exit codes.

## Integration points
This is part of daemon startup and per-connection admission control. `serve.c` calls `dcc_check_client()` before servicing a job, and `stats.c` reuses it for the HTTP stats endpoint.

## Risks
The RFC2553 implementation appears to call `dcc_listen_by_addr()` with `res->ai_addr` rather than the current `ai->ai_addr`, which is worth scrutiny because it could bind the wrong candidate. Backlog is hard-coded to 1024. Failure handling closes sockets but returns generic bind errors.

## Test/build signals
Signals include successful daemon binds on IPv4/IPv6 configurations, correct rejection of invalid ports/listen addresses, and ACL-driven allow/deny logging for inbound connections.
