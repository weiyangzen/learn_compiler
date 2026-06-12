# Research: sources/cmake/Source/CTest/cmUVJobServerClient.cxx

## Purpose
Implements a libuv-aware GNU/BSD make jobserver client so CTest can coordinate parallel work with an ambient jobserver instead of oversubscribing the machine.

## Important APIs/Data Structures
- The internal `Impl` class owns token accounting (`HeldTokens`, `NeedTokens`), implicit-token handling, and the callback contract for `OnToken`/`OnDisconnect`.
- The POSIX-specific `ImplPosix` backend parses `MAKEFLAGS`, supports both pipe-fd and fifo jobserver transports, and wires them into libuv read/write callbacks.
- Public methods `RequestToken`, `ReleaseToken`, and static `Connect` forward to the hidden implementation.

## Control Flow
- Connection starts by parsing the last jobserver-related flag from `MAKEFLAGS`, then opening either inherited file descriptors or a fifo and validating read/write capability.
- Token requests prefer the implicit token when available; otherwise they increment `NeedTokens` and start asynchronous reads to wait for explicit tokens from the jobserver.
- Read callbacks treat each received byte as one token, write callbacks return explicit tokens, and disconnect paths stop reading and notify the caller with the libuv error code.

## Dependencies
- Depends on libuv, POSIX fd/fifo APIs on non-Windows platforms, `cmSystemTools`, `cmStringAlgorithms`, and small CMake wrapper utilities.

## Integration Points
- Used by higher-level CTest scheduling code that wants to share concurrency limits with an outer `make -j` or compatible jobserver context.
- The Windows branch currently returns `cm::nullopt`, so integration is intentionally platform-asymmetric.

## Risks
- Jobserver behavior is protocol-sensitive; malformed `MAKEFLAGS`, stale descriptors, or broken fifo semantics lead to silent fallback or disconnect handling.
- Token accounting must stay exact: off-by-one errors would either oversubscribe or deadlock parallel work.
- Because Windows is unimplemented, callers must tolerate `Connect` failure and degrade cleanly.

## Test/Build Signals
- Strong signals include successful `Connect`, token callback activity, `GetHeldTokens`/`GetNeedTokens` debug values, and disconnect callbacks carrying the libuv status.
