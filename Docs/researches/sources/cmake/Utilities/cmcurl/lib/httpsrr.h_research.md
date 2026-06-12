# Research: sources/cmake/Utilities/cmcurl/lib/httpsrr.h

## Purpose
`httpsrr.h` declares the internal representation and helper APIs for DNS HTTPS resource records.

## Important APIs/Data Structures
- `struct Curl_https_rrinfo`: stores RR name, target, IPv4/IPv6 hints, ECH config, parsed ALPN IDs, port, priority, and status flags such as `mandatory`, `no_def_alpn`, `port_set`, and `complete`.
- `Curl_httpsrr_set()`, `Curl_httpsrr_dup_move()`, `Curl_httpsrr_cleanup()`, `Curl_httpsrr_applicable()`: the core manipulation API.
- `Curl_httpsrr_from_ares()`: optional c-ares import path.
- `Curl_httpsrr_print()` and `Curl_httpsrr_trace()`: verbose/debug helpers.
- Constants `HTTPS_RR_CODE_*`: wire-format SvcParam key codes from RFC 9460.
- `MAX_HTTPSRR_ALPNS` and `CURL_MAXLEN_host_name`: storage-related limits.

## Control Flow
- The struct layout shows a two-stage workflow: populate `Curl_https_rrinfo` from DNS data, mark it `complete`, then let connection logic decide whether it is applicable.
- Debug helpers are optional and disappear behind a no-op macro when verbose mode is not enabled.

## Dependencies
- Requires `curl_setup.h`.
- Uses c-ares types only when `USE_ARES` is defined.
- References internal curl types such as `struct Curl_easy` and `struct dynbuf`.

## Integration Points
- Included by DNS resolution and connection-setup code that wants HTTPS RR data.
- The ALPN and ECH-related fields connect DNS resolution directly to transport-protocol and TLS feature selection.

## Risks
- The struct is not opaque and contains ownership-bearing pointers, so direct misuse by callers could cause double frees or incomplete cleanup.
- `MAX_HTTPSRR_ALPNS` hard-limits stored ALPN IDs; extra known IDs are silently dropped once the fixed array fills.

## Test/Build Signals
- Entire header is gated by `USE_HTTPSRR`.
- c-ares import declarations appear only when `USE_ARES` is enabled.
- `Curl_httpsrr_trace` becomes a macro no-op in non-verbose builds, so tests that rely on trace output need the right build flags.
