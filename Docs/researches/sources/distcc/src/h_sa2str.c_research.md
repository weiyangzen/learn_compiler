# Research: sources/distcc/src/h_sa2str.c

## Purpose
- Tiny command-line test for socket-address formatting.

## Important APIs/Data Structures
- Single `main`.
- Constructs a `struct sockaddr_in`, then calls `dcc_sockaddr_to_string`.

## Control Flow
- Hardcodes an IPv4 address and port, converts them to network byte order, formats them through the net utility, prints the string, and frees the returned buffer.

## Dependencies
- Depends on `netutil.h` and related socket headers.
- The substantive formatting implementation is in `netutil.c`.

## Integration Points
- Useful for validating the logging/debug formatting that other network paths use when reporting peers.

## Risks
- Only exercises one address family and a fixed example.
- As a harness, it provides shallow coverage of the formatter’s portability branches.

## Test/Build Signals
- Good smoke test for `dcc_sockaddr_to_string` allocation and formatting.
- Build success confirms the net utility API remains callable from standalone code.
