# Research: sources/distcc/src/clinet.h

## Purpose
`clinet.h` declares distcc's client-side TCP connection helpers.

## Important APIs/Data Structures
- `dcc_connect_by_name(const char *host, int port, int *p_fd)`: hostname-based connection entry point.
- `dcc_connect_by_addr(struct sockaddr *sa, size_t salen, int *p_fd)`: concrete-address connection entry point.
- It forward-declares `struct sockaddr` rather than including socket headers directly.

## Control Flow
The header contains no runtime logic; it defines the interface between host-selection/remote-execution code and the networking implementation in `clinet.c`.

## Dependencies
Consumers need socket types and `size_t` available before including or compiling against these declarations.

## Integration Points
Remote connection setup, authentication bootstrap, and other client networking code call through this header to reach `clinet.c`.

## Risks
The header is intentionally thin and not self-sufficient, so include ordering matters. Any caller that passes the wrong sockaddr family or length will surface failures only at runtime.

## Test/Build Signals
Compilation of connection consumers is the main build signal. Functional tests belong to the implementation layer and should verify both declarations map correctly to runtime behavior.
