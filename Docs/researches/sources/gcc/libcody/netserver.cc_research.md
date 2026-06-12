# Research: sources/gcc/libcody/netserver.cc

## Purpose
`sources/gcc/libcody/netserver.cc` implements libcody’s server-side listening socket helpers when networking is enabled. It creates bound listening sockets for Unix-domain or IPv6 endpoints and normalizes error handling for higher-level server setup code.

## Important APIs/Data Structures
- `Cody::ListenSocket` is the generic bind-and-listen helper for an already populated socket address.
- `Cody::ListenLocal` builds a `sockaddr_un` from a path and delegates to `ListenSocket`.
- `Cody::ListenInet6` resolves a hostname, patches in the requested port, binds the first usable IPv6 address, and starts listening.
- As in the client helper, an optional `char const **e` output parameter carries phase strings such as `"binding socket"` or `"listening socket"`.
- Uses the same POSIX address structures as the client side: `sockaddr`, `sockaddr_un`, `sockaddr_in6`, and `addrinfo`.

## Control Flow
- Compilation is gated by `#if CODY_NETWORKING`.
- `ListenSocket` creates a stream socket, binds it to the supplied address, and calls `listen`, defaulting the backlog to `17` when the caller passes `0`.
- `ListenLocal` validates the Unix-domain path length, clears the non-path prefix of `sockaddr_un`, populates the address, and calls the generic helper.
- `ListenInet6` first allocates an IPv6 socket, then resolves the host using `getaddrinfo(name, "0", ...)` because the port is patched manually later.
- It iterates candidate addresses, overwrites `sin6_port`, detects out-of-range ports via `htons`/`ntohs`, binds the first workable address, frees the resolver results, and then calls `listen`.
- Any failure path preserves `errno`, closes the descriptor, frees `addrinfo` if still held, and records the failing phase string.

## Dependencies
- Includes `internal.hh` and is controlled by `CODY_NETWORKING`.
- Uses POSIX networking APIs and headers: `socket`, `bind`, `listen`, `close`, `getaddrinfo`, `freeaddrinfo`, `gai_strerror`, `htons`, and `ntohs`.
- Depends on Unix-like headers such as `<sys/un.h>`, `<arpa/inet.h>`, and `<unistd.h>`.

## Integration Points
- Supplies low-level listener creation for higher-level libcody server/session code, likely preceding accept loops elsewhere in the library or embedding application.
- Mirrors the conventions of `netclient.cc`, making transport setup consistent across both sides of the protocol.
- The backlog parameter gives callers a small configuration hook while preserving a built-in default.

## Risks
- No socket options such as `SO_REUSEADDR` are applied here; callers relying on rapid restarts may see bind failures after unclean shutdowns.
- Like the client side, the IPv6-only implementation does not offer built-in IPv4 fallback.
- The default backlog value `17` is a library policy choice that may be surprising or undersized for some workloads.
- Unix-domain socket setup does not unlink stale pathnames, so preexisting filesystem entries can cause bind failures unless managed externally.

## Test/Build Signals
- Functional validation should cover successful Unix-domain and IPv6 listeners, bind failures on occupied paths/ports, invalid ports, and explicit backlog handling.
- A successful call returns a listening descriptor; failures return `-1` with `errno` and an optional phase string suitable for diagnostics.
- Compile/link success requires that the build enables `CODY_NETWORKING` on a platform with the expected socket APIs.
- Because the code frees resolver results before `listen`, memory-leak checks around repeated setup/teardown are a useful signal.
