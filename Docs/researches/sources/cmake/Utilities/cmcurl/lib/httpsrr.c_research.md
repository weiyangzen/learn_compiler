# Research: sources/cmake/Utilities/cmcurl/lib/httpsrr.c

## Purpose
`httpsrr.c` parses, stores, prints, and validates DNS HTTPS resource record data used for protocol and endpoint hints such as ALPN, port overrides, address hints, and ECH configuration.

## Important APIs/Data Structures
- `struct Curl_https_rrinfo` is defined in the paired header and is the central state object this file mutates.
- `Curl_httpsrr_set()`: stores a single HTTPS RR SvcParam value into the `rrinfo` struct.
- `Curl_httpsrr_dup_move()`: shallow-copies the struct blob and zeroes the source, effectively transferring ownership.
- `Curl_httpsrr_cleanup()`: frees all dynamically allocated RR fields.
- `Curl_httpsrr_applicable()`: checks whether an RR applies to the current connection, primarily based on target alias mode and port.
- `Curl_httpsrr_from_ares()`: when c-ares support is enabled, reads HTTPS RRs from an `ares_dns_record_t`.
- Debug helpers `Curl_httpsrr_print()` and `Curl_httpsrr_trace()` format the RR contents for logging.
- Internal helper `httpsrr_decode_alpn()` parses wire-format ALPN ID lists into known `enum alpnid` values.

## Control Flow
- `Curl_httpsrr_set()` is a key-based dispatcher over RFC 9460 SvcParam codes. It sets booleans for mandatory/no-default-alpn, decodes ALPN lists, copies IPv4/IPv6 hints and ECH config blobs, and parses a two-byte port override.
- Unknown keys are ignored rather than treated as hard failures, matching extensible RR semantics.
- `Curl_httpsrr_applicable()` deliberately accepts only alias-style target usage in this subset: the target must be absent or `"."`, and any port override must match `data->conn->remote_port`.
- When `USE_ARES` is enabled, `Curl_httpsrr_from_ares()` scans answer records for `ARES_REC_TYPE_HTTPS`, copies the record target if present, stores priority, iterates over params via `httpsrr_opt()`, and marks `complete` based on the aggregate result.
- Logging helpers build a human-readable summary including ALPN names, port, address hints, and ECH byte length.

## Dependencies
- Requires `USE_HTTPSRR`.
- Depends on internal connection state, tracing, string duplication, and IP text formatting.
- Optionally depends on c-ares DNS record APIs when `USE_ARES` is enabled.

## Integration Points
- Feeds higher-level connection setup that wants DNS-supplied transport hints such as ALPN preference, address hints, or ECH configuration.
- `Curl_httpsrr_trace()` integrates with curl's DNS tracing path for verbose diagnostics.
- `Curl_httpsrr_applicable()` ties RR interpretation back to the active connection and port selection logic.

## Risks
- The parser intentionally ignores unknown SvcParam codes, which is protocol-friendly but can hide unsupported mandatory semantics unless another layer checks them.
- `Curl_httpsrr_dup_move()` is a raw struct copy plus zeroing, so it relies on the struct being safe for shallow transfer and on callers not retaining aliases into moved buffers.
- Applicability logic in the inspected code is intentionally narrow; if service-mode targets need to be honored elsewhere, this helper alone is insufficient.

## Test/Build Signals
- Built only when `USE_HTTPSRR` is enabled, with optional c-ares integration under `USE_ARES`.
- Strong validation targets include ALPN wire decoding, address-hint length validation, c-ares record import, and debug string rendering under `CURLVERBOSE`.
