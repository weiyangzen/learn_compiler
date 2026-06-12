# Research: sources/cmake/Utilities/cmcurl/lib/doh.h

## Purpose
Declares the DNS-over-HTTPS interface, shared enums, slot layout, and data structures used both by runtime code and unit-test declarations, even when DoH support is compiled out.

## Important APIs/data structures
- Shared enums: `DOHcode`, `DNStype`.
- Slot enum `doh_slot_num` and `DOH_SLOT_COUNT`.
- Metadata key `CURL_EZM_DOH_PROBE`.
- Request/response state structs: `doh_request`, `doh_response`, `doh_probes`.
- Decoded data structs: `dohaddr`, `dohentry`, optional `dohhttps_rr`.
- Main APIs: `Curl_doh`, `Curl_doh_take_result`, `Curl_doh_cleanup`, `Curl_doh_wanted`.

## Control flow
- Header-level compile-time control provides no-op or failure macros when `CURL_DISABLE_DOH` is set.
- Outside that gate, the structs model a fan-out/fan-in workflow: multiple probe slots, per-slot response bodies, and a merged decoded result.

## Dependencies
- `urldata.h` and forward declaration of `struct Curl_resolv_async`.
- Optional `USE_HTTPSRR` fields and constants.
- Backed by [`doh.c`](sources/cmake/Utilities/cmcurl/lib/doh.c).

## Integration points
- Used by resolver code to start and harvest DoH operations.
- Shared by unit-test prototypes because enums are intentionally defined outside the feature gate.

## Risks
- Slot numbering is baked into existing code and comments note the explicit values are intentional.
- Consumers must handle the `CURL_DISABLE_DOH` macro substitutions correctly.

## Test/build signals
- Constants like `DOH_MAX_ADDR`, `DOH_MAX_CNAME`, and `DOH_MAX_HTTPS` reveal decoding limits that tests should exercise.
- The compile-time stub macros are part of the public internal contract for no-DoH builds.
