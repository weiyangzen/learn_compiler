# Research: sources/distcc/src/clinet.c

## Purpose
`clinet.c` implements the client's TCP connection setup, including name resolution, nonblocking connect with timeout, and IPv4/IPv6 support when RFC2553 APIs are enabled.

## Important APIs/Data Structures
- `dcc_connect_by_addr(struct sockaddr *sa, size_t salen, int *p_fd)`: opens a socket and performs a timed nonblocking connect to a concrete address.
- `dcc_connect_by_name(const char *host, int port, int *p_fd)`: resolves a host name and tries one or more concrete addresses.
- Constant `dcc_connect_timeout = 4`: shared timeout used by the write-select phase.

## Control Flow
`dcc_connect_by_name()` resolves the host via `getaddrinfo()` or `gethostbyname()`, then calls `dcc_connect_by_addr()`. The address-level routine creates a socket, marks it nonblocking, retries `connect()` around some transient `EINTR`/`EAGAIN` cases, waits for writability with `dcc_select_for_write()`, and then inspects `SO_ERROR` to determine the final outcome.

## Dependencies
The implementation depends on socket APIs, `poll`, DNS resolution functions, distcc utility helpers like `dcc_set_nonblocking()` and `dcc_sockaddr_to_string()`, and exit-code/logging infrastructure.

## Integration Points
Remote host execution code uses this layer to establish TCP sessions before optional authentication and protocol exchange begin. The exported timeout constant is also declared in `distcc.h` for shared use.

## Risks
Connection behavior varies by platform and build configuration because name resolution uses either modern RFC2553 APIs or legacy IPv4-only calls. Timeouts are coarse and not reduced across all retry loops. Error reporting is host oriented but not deeply contextualized, which can make intermittent network failures hard to diagnose.

## Test/Build Signals
Relevant signals are successful IPv4/IPv6 connects, timeout handling, and clean failure for nonexistent hosts or unreachable ports. Build-time signals include compiling both RFC2553 and legacy paths.
