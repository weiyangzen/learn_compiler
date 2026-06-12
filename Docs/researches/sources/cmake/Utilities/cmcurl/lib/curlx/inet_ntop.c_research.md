# Research: sources/cmake/Utilities/cmcurl/lib/curlx/inet_ntop.c

## Purpose
- Supplies a portable fallback for `inet_ntop()` when the platform lacks a native implementation.

## Important APIs/Data Structures
- Public entry point is `curlx_inet_ntop(int af, const void *src, char *buf, size_t size)`.
- Internal helpers are `inet_ntop4` and `inet_ntop6`.
- Uses local constants for IPv6 and word sizing and a small temporary compression-state struct in `inet_ntop6`.

## Control Flow
- Compiled only when `HAVE_INET_NTOP` is absent.
- Dispatcher selects IPv4 or IPv6 formatting by address family; unknown families set `errno = SOCKEAFNOSUPPORT`.
- IPv6 formatting builds a word array, finds the longest zero run for `::` compression, recognizes embedded IPv4 endings, formats lowercase hex, checks output capacity, then copies into the destination.

## Dependencies
- Depends on `curl_setup.h`, `curlx/inet_ntop.h`, `curlx/snprintf.h`, and `curlx/strcopy.h`.
- Uses socket-family constants from system networking headers when available.

## Integration Points
- Gives the rest of cmcurl a uniform printable-address routine even on older or unusual platforms.
- Works with builds that parse IPv6 even when full `USE_IPV6` runtime support is disabled by defining a local fallback `AF_INET6`.

## Risks
- Buffer sizing is caller-sensitive; undersized buffers fail with `errno` set.
- The fallback behavior may differ slightly from native platform `inet_ntop()` formatting details.

## Test/Build Signals
- Fallback only compiles on platforms without native `inet_ntop`, so dedicated fallback builds are needed to exercise it.
- The code includes explicit capacity/error handling that should be covered by IPv4/IPv6 formatting tests.

