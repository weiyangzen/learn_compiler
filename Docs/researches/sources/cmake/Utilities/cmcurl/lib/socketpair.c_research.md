# Research: sources/cmake/Utilities/cmcurl/lib/socketpair.c

## Purpose
Implements curl's internal wakeup channel abstraction used to interrupt poll/select loops. It selects the best available primitive at build time: `eventfd`, `pipe`, Unix `socketpair`, or a loopback TCP fallback.

## Important APIs/Data Structures
- `Curl_wakeup_init()` creates the wakeup pair.
- `Curl_wakeup_signal()` writes a byte or counter increment to trigger wakeup.
- `Curl_wakeup_consume()` drains queued wakeups, optionally fully.
- `Curl_wakeup_destroy()` closes resources.
- Internal implementations are split across `wakeup_eventfd()`, `wakeup_pipe()`, `wakeup_socketpair()`, and `wakeup_inet()`.

## Control Flow
- Compile-time `#ifdef` selection chooses one backend implementation.
- `wakeup_inet()` is the most complex fallback: it opens a loopback listener, connects to itself, accepts, verifies data flow using random bytes, then optionally switches endpoints to nonblocking mode.
- Runtime signaling loops tolerate interrupt and would-block conditions and treat an already-pending wakeup as success.
- Consume logic repeatedly reads until drained or until one read completes when `all` is false.

## Dependencies
- Uses socket abstractions from `curl_setup.h`, `urldata.h`, and `curlx/nonblock.h`.
- Fallback verification depends on `rand.h`, `select.h`, `Curl_poll`, `sread`, and `swrite`.
- Platform conditionals cover Unix, Windows/Cygwin, `SO_NOSIGPIPE`, `pipe2`, `fcntl`, and `eventfd`.

## Integration Points
- Serves multi-interface/event-loop code that needs a cross-platform self-wakeup primitive.
- Pairs with the declarations in `socketpair.h`.
- Uses curl socket wrappers instead of raw syscalls where portability matters.

## Risks
- The loopback fallback is operationally heavier and more failure-prone than native primitives because it depends on bind/listen/connect/accept and a timed verification round-trip.
- Correct close/nonblocking handling varies by backend; descriptor leaks or duplicated closes would be easy regressions in this file.
- Shared-socket semantics under `eventfd` mean both array slots reference the same descriptor, so callers must respect the destroy logic.

## Test/Build Signals
- Entire file is disabled by `CURL_DISABLE_SOCKETPAIR`.
- Major build switches are `USE_EVENTFD`, `HAVE_PIPE`, `HAVE_SOCKETPAIR`, `USE_UNIX_SOCKETS`, `USE_SO_NOSIGPIPE`, and `USE_WINSOCK`.
- No explicit unit-test annotations are present, but the fallback path contains self-verification by sending random bytes through the constructed pair.
