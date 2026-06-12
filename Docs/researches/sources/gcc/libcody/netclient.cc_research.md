# Research: sources/gcc/libcody/netclient.cc

## Purpose
`sources/gcc/libcody/netclient.cc` provides libcody’s client-side socket opening helpers when networking support is enabled. It turns Unix-domain or IPv6 endpoint descriptions into connected stream sockets and standardizes error reporting through `errno` plus optional textual context.

## Important APIs/Data Structures
- `Cody::OpenSocket` is the generic helper that creates a stream socket and attempts `connect`.
- `Cody::OpenLocal` packages a filesystem path into `sockaddr_un` and delegates to `OpenSocket`.
- `Cody::OpenInet6` resolves a host name to IPv6 addresses via `getaddrinfo`, patches in the caller’s port, and attempts to connect.
- The optional `char const **e` output parameter carries a human-readable phase string such as `"creating socket"` or `"connecting socket"`.
- OS socket structures involved are `sockaddr`, `sockaddr_un`, `sockaddr_in6`, and `addrinfo`.

## Control Flow
- The whole file is compiled only under `#if CODY_NETWORKING`, so non-networking builds exclude it entirely.
- `OpenSocket` allocates a socket from the family embedded in the supplied `sockaddr`, then either returns the connected descriptor or jumps to a shared cleanup block that preserves `errno`, closes the descriptor, and stores the error phase string.
- `OpenLocal` validates the pathname length against `sun_path`, zeroes the leading structure bytes, writes the address, and calls `OpenSocket`.
- `OpenInet6` creates an IPv6 stream socket first, then resolves the host name. It iterates the returned addresses, writes the requested port into each candidate, rejects port overflow with `EINVAL`, and stops on the first successful `connect`.
- Failure cleanup also frees `addrinfo` results, preserving the last `errno` or setting it to `0` after `getaddrinfo` string errors.

## Dependencies
- Depends on `internal.hh` for shared internal declarations and `CODY_NETWORKING`.
- Uses POSIX networking headers and APIs: `socket`, `connect`, `close`, `getaddrinfo`, `freeaddrinfo`, `gai_strerror`, `htons`, and `ntohs`.
- Requires Unix-like facilities such as `<unistd.h>`, `<sys/un.h>`, and IPv6 networking headers.

## Integration Points
- Intended to be called by higher-level libcody client/session code that needs a connected file descriptor but does not want to duplicate endpoint setup logic.
- The phase-string output integrates with higher-level error formatting, allowing callers to distinguish socket creation, resolution, and connection failures.
- Shares conventions with `netserver.cc`, making client and server network setup symmetric within libcody.

## Risks
- `OpenInet6` creates one socket before iterating resolved addresses, so it assumes a single descriptor can be reused across connect attempts; that is acceptable for sequential `connect` retries but narrows flexibility compared with per-address socket creation.
- After `getaddrinfo` errors, `errno` is set to `0`, so callers must inspect the textual error string rather than relying solely on `errno`.
- The helper is IPv6-only; environments that require IPv4 fallback need another path elsewhere.
- Unix-domain socket path truncation is guarded, but callers must still manage filesystem lifecycle and permissions for local sockets.

## Test/Build Signals
- Successful compilation is gated by `CODY_NETWORKING`; missing socket headers or platform support will surface immediately.
- Functional tests should cover successful Unix-domain and IPv6 connections, overlong local socket names, name-resolution failures, and invalid ports.
- Observable success is a valid connected file descriptor; observable failure is `-1`, preserved `errno`, and where requested an explanatory phase string.
- Link failures against socket APIs would indicate build-system mismatches between configured networking support and platform libraries.
