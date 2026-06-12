# Research: sources/cmake/Utilities/cmlibuv/src/inet.c

## Purpose
This file provides libuv-owned implementations of IPv4 and IPv6 text/binary address conversion. It avoids relying on platform `inet_ntop()` / `inet_pton()` behavior and gives libuv consistent parsing and formatting semantics.

## Important APIs/Data Structures
- Public entry points: `uv_inet_ntop()` and `uv_inet_pton()`.
- Internal helpers: `inet_ntop4()`, `inet_ntop6()`, `inet_pton4()`, and `inet_pton6()`.
- Constant buffer sizes `UV__INET_ADDRSTRLEN` and `UV__INET6_ADDRSTRLEN`.
- The implementation reuses `uv__strscpy()` for safe destination writes.

## Control Flow
- `uv_inet_ntop()` dispatches on address family and returns `UV_EAFNOSUPPORT` for unsupported families.
- IPv4 formatting is a direct dotted-decimal `snprintf()` into a temporary buffer followed by bounded copy-out.
- IPv6 formatting first converts bytes into 16-bit words, finds the longest zero run for `::` compression, detects embedded IPv4 forms, formats into a temporary string, then copies to the caller buffer.
- `uv_inet_pton()` validates pointers, strips a `%zone` suffix from IPv6 text when present, and dispatches to the appropriate parser.
- The parsers reject malformed octets, overlong hex groups, duplicate `::`, incomplete addresses, and invalid embedded IPv4 forms.

## Dependencies
- Internal headers: `uv.h`, `uv-common.h`.
- C library/system headers: `stdio.h`, `string.h`, `stdint.h`.
- Socket address family constants from the platform through `uv.h`.

## Integration Points
- Resolver, TCP/UDP setup, and interface-reporting code can use these routines for stable text/binary address translation.
- The file depends on `strscpy.c` through `uv__strscpy()` for final buffer writes.

## Risks
- IPv6 formatting and parsing are dense and branch-heavy; regressions in zero-run compression or embedded IPv4 detection are easy to introduce.
- The buffer APIs rely on caller-provided lengths and return libuv errors rather than POSIX `errno`, so incorrect caller assumptions can mask truncation handling.
- Zone-id stripping for IPv6 is intentionally minimal and only removes the textual `%...` portion before parsing.

## Test/Build Signals
- The implementation is platform-neutral C, so behavioral consistency is a major reason for keeping it in-tree.
- It uses fixed temporary buffers sized to protocol maxima, which is a strong signal that address canonicalization tests should cover near-limit strings.
