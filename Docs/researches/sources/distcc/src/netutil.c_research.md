# Research: sources/distcc/src/netutil.c

## Purpose
- Provides small network utility helpers for toggling blocking mode, enabling deferred accept, and formatting socket addresses.

## Important APIs/Data Structures
- Exports `dcc_set_blocking`, `dcc_set_nonblocking`, `dcc_defer_accept`, and `dcc_sockaddr_to_string`.
- Contains two `dcc_sockaddr_to_string` implementations depending on feature availability: one using `getnameinfo`, another using manual IPv4 formatting.
- Uses `struct sockaddr` and family-specific casts rather than custom types.

## Control Flow
- Blocking helpers fetch current fd flags and add/remove the nonblocking bit.
- `dcc_defer_accept` optionally enables `TCP_DEFER_ACCEPT` based on environment and platform support.
- Address formatting checks for null sockets, then either delegates to `getnameinfo` or formats AF_INET by hand, allocating the result string for the caller.

## Dependencies
- Depends on `netutil.h`, `exitcode.h`, and unlisted helpers for environment reads and formatted allocation.
- Uses socket, fcntl, and TCP option APIs.

## Integration Points
- Shared by discovery, monitoring notification, and general transport/logging code.
- Address-to-string conversion is especially important for user-facing diagnostics and tracing.

## Risks
- Socket-family coverage depends on compile-time branches; fallback code is narrower than the feature-rich path.
- Silent failure in blocking-mode setters could make later IO behavior surprising.

## Test/Build Signals
- Good candidate for socket-pair and synthetic-address tests.
- Cross-platform conditional code suggests portability regressions are a recurring maintenance concern.
