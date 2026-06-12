# Research: sources/cmake/Utilities/cmcurl/lib/curlx/nonblock.c

## Purpose
- Implements a portable helper to toggle a socket between blocking and non-blocking mode across many platform APIs.

## Important APIs/Data Structures
- Exposes `curlx_nonblock(curl_socket_t sockfd, int nonblock)`.
- No custom structs are used; the implementation is a cascade of backend-specific system calls.

## Control Flow
- Compile-time selection chooses one of several strategies: `fcntl(O_NONBLOCK)`, `IoctlSocket(FIONBIO)` for Amiga, `ioctl(FIONBIO)`, `ioctlsocket(FIONBIO)` on Windows, or `setsockopt(SO_NONBLOCK)` on Orbis.
- The `fcntl` path first reads existing flags and returns early if the requested mode is already set.

## Dependencies
- Depends on `curl_setup.h`, optional `sys/ioctl.h`/`fcntl.h`, and `curlx/nonblock.h`.

## Integration Points
- Provides a single nonblocking toggle routine for socket code elsewhere in cmcurl, insulating callers from OS-specific APIs.

## Risks
- The exact behavior and error reporting vary by backend.
- Unsupported platforms fail at compile time with `#error` rather than at runtime.

## Test/Build Signals
- Platform diversity is the main build signal; each backend branch needs at least one representative build.
- Runtime tests should verify both blocking and non-blocking transitions and the no-op early return on already-correct `fcntl` state.

