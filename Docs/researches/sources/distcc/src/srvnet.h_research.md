# Research: sources/distcc/src/srvnet.h

## Purpose
Declares the server networking surface used by distccd to listen for connections and verify accepted clients.

## Important APIs/data structures
- `dcc_socket_listen()` creates a listening socket for a port and optional address.
- `is_a_socket()` is a small fd-type probe.
- `dcc_check_client()` evaluates a peer address against a `dcc_allow_list`.
- Forward declaration of `struct dcc_allow_list` keeps ACL internals out of networking consumers.

## Control flow
No runtime logic is present in the header. It simply exposes the socket/ACL entry points implemented in `srvnet.c`.

## Dependencies
Requires `struct sockaddr` visibility from system socket headers at include sites.

## Integration points
Included by daemon startup code, request-serving code, and the stats server.

## Risks
The header is intentionally thin, so callers must know to provide valid socket-header includes and correctly managed ACL lists from elsewhere.

## Test/build signals
Successful compilation with socket types in scope and correct linkage to `srvnet.c` are the main build signals.
