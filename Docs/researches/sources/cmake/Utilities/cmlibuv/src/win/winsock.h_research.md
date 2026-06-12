# Research: sources/cmake/Utilities/cmlibuv/src/win/winsock.h

## Purpose
This header supplements Windows socket headers with missing constants and private AFD/TDI definitions that libuv's Windows networking backend requires. It is the compile-time contract for the low-level winsock workaround code in `winsock.c`.

## Important APIs/Data Structures
- Compatibility constants such as `SO_UPDATE_CONNECT_CONTEXT`, `IPV6_V6ONLY`, `IPV6_HOPLIMIT`, `SIO_BASE_HANDLE`, multicast source-group constants, and TCP keepalive option values.
- `struct tcp_keepalive` and missing `TCP_KEEPIDLE`/`TCP_KEEPINTVL`/`TCP_KEEPCNT` definitions for toolchains that do not expose them directly.
- TDI receive flags such as `TDI_RECEIVE_NORMAL`, `TDI_RECEIVE_PEEK`, and `TDI_RECEIVE_PARTIAL`.
- AFD constants and control codes including `AFD_OVERLAPPED`, `AFD_POLL_*`, `IOCTL_AFD_RECEIVE`, `IOCTL_AFD_RECEIVE_DATAGRAM`, and `IOCTL_AFD_POLL`.
- Request payload structures `AFD_RECV_DATAGRAM_INFO` and `AFD_RECV_INFO`, plus the helper declaration `uv__convert_to_localhost_if_unspecified`.

## Control Flow
- There is no runtime logic in this file. The only control flow is conditional compilation that adds missing declarations when system headers do not provide them.
- The AFD control-code macros encode device, operation, and method values used later by `pNtDeviceIoControlFile` calls in `winsock.c`.

## Dependencies
- Public Windows socket headers: `winsock2.h`, `iptypes.h`, `mswsock.h`, `ws2tcpip.h`, and `windows.h`.
- `winapi.h` for NT control-code support such as `METHOD_NEITHER` and `FILE_DEVICE_NETWORK`.

## Integration Points
- `winsock.c` is the direct consumer of nearly every symbol defined here.
- Other Windows backend networking files can include this header to share the same private socket and polling vocabulary.

## Risks
- AFD and TDI values are effectively private kernel-facing contracts. They are stable enough for libuv's purposes, but they are not as future-proof as normal winsock APIs.
- Header-level compatibility shims can mask SDK differences; if a toolchain eventually ships conflicting definitions, this file becomes a collision point.
- Because it defines low-level receive and poll request layouts, any structural mismatch would break runtime I/O in ways the compiler cannot detect.

## Test/Build Signals
- Cross-toolchain compilation is the main signal: this file exists to make older SDKs and MinGW variants build successfully.
- Runtime validation comes indirectly through `winsock.c` behavior, especially AFD receive and poll operations that depend on these struct layouts and control codes.
