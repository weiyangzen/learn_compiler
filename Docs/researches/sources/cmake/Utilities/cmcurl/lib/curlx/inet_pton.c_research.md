# Research: sources/cmake/Utilities/cmcurl/lib/curlx/inet_pton.c

## Purpose
- Supplies a portable fallback for `inet_pton()` when the platform lacks one.

## Important APIs/Data Structures
- Public entry point is `curlx_inet_pton(int af, const char *src, void *dst)`.
- Internal helpers are `inet_pton4` and `inet_pton6`.
- Uses `curlx_hexval` from `strparse.h` to decode hexadecimal digits in IPv6 parsing.

## Control Flow
- Compiled only when `HAVE_INET_PTON` is absent.
- IPv4 parsing accepts only dotted-decimal quads, rejecting shorthand and out-of-range octets.
- IPv6 parsing handles `::` compression, mixed IPv6/IPv4 endings, hexadecimal runs, and manual overlapping-region expansion when backfilling compressed zeros; unknown families return `-1` with `errno = SOCKEAFNOSUPPORT`.

## Dependencies
- Depends on `curl_setup.h`, `curlx/inet_pton.h`, and `curlx/strparse.h`.

## Integration Points
- Provides a uniform textual-address parsing helper for the rest of cmcurl on targets without a native `inet_pton()`.
- Like the `ntop` fallback, it supports parsing IPv6 literals even if the broader build lacks full `USE_IPV6`.

## Risks
- Parsing is intentionally strict; callers relying on legacy IPv4 shorthand or non-standard forms will fail.
- Fallback-only code paths can go stale if most builds use the native system function.

## Test/Build Signals
- Requires fallback-specific builds to exercise.
- Edge cases worth testing include `::` compression, embedded IPv4, invalid hextet counts, and unsupported address families.

