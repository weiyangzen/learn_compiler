# Research: sources/gcc/gcc/ada/socket.c

## Purpose
This file is GNAT's C portability layer for socket services. It hides host-specific differences in signal suppression, host/service lookup, `fd_set` handling, `ioctl`, address conversion, and optional IPv6 name resolution so Ada code can call a stable `__gnat_*` surface.

## Important APIs/data structures
- Exported entry points include `__gnat_disable_sigpipe`, `__gnat_create_signalling_fds`, `__gnat_gethostbyname`, `__gnat_getservbyport`, `__gnat_socket_ioctl`, `__gnat_getaddrinfo`, and `__gnat_minus_500ms`.
- The file standardizes access to opaque libc structs through helpers like `__gnat_hostent_h_name` and `__gnat_servent_s_port`.
- `IOCTL_Req_T` normalizes the request type for `ioctl`/`ioctlsocket`.
- On VxWorks it fabricates `hostent` state via static buffers such as `vxw_h_name` and `vxw_h_addr_list`.

## Control flow
- Compile-time feature gates dominate the file: almost every service has a Windows, VxWorks, reentrant-`*_r`, or generic libc branch.
- Signal-handling setup first prefers `SO_NOSIGPIPE`, otherwise ignores `SIGPIPE` process-wide when needed.
- Host/service lookups follow a three-tier strategy: use reentrant libc calls when available, use VxWorks-specific APIs when required, otherwise wrap non-reentrant libc calls and expect higher-level locking.
- `fd_set` helpers provide insert/remove/scan operations and avoid exposing platform layout to Ada.
- IPv4/IPv6 conversion wrappers either defer to native APIs or provide selective fallbacks for Windows, HP-UX, and VxWorks.

## Dependencies
- Includes `gsocket.h`, `raise.h`, libc socket headers via that umbrella, and optional OS headers such as `signal.h`.
- Uses platform APIs including `setsockopt`, `pipe`, `read`, `write`, `hostGetByName`, `WSAStringToAddressA`, `getaddrinfo`, and `gai_strerror`.
- Depends on preprocessor feature probes like `HAVE_SOCKETS`, `HAVE_GETxxxBYyyy_R`, `HAVE_INET_PTON`, and `AF_INET6`.

## Integration points
- Built as `socket.o` in `sources/gcc/gcc/ada/gcc-interface/Makefile.in`.
- Serves the Ada sockets runtime, especially code expecting reentrant lookup wrappers and struct accessors instead of direct C layout knowledge.
- `__gnat_minus_500ms` feeds timeout compensation logic for Windows socket behavior in higher Ada layers.

## Risks
- Non-reentrant fallback branches require caller-side mutual exclusion; misuse can cause data races in resolver state.
- VxWorks uses static buffers for lookup results, so concurrency expectations are tighter there.
- Manual fallback strings and feature tests can drift from newer platform behavior.
- `__gnat_getaddrinfo` returns `-1` on unsupported builds rather than emulating richer error codes, which can flatten diagnostics.

## Test/build signals
- The Ada GCC-interface makefile explicitly builds `socket.o` from `socket.c` and `gsocket.h`.
- The file is heavily conditioned on target macros, so meaningful validation is target-matrix build coverage rather than unit tests.
- No direct test harness is present here; confidence comes from successful runtime builds and exercised socket features on supported hosts.
