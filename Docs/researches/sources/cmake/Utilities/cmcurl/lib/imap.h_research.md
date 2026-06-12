# Research: sources/cmake/Utilities/cmcurl/lib/imap.h

## Purpose
`imap.h` is the minimal public header for libcurl's IMAP protocol module. It exposes authentication preference flags and the external protocol descriptor implemented in `imap.c`.

## Important APIs and Data Structures
- `IMAP_TYPE_CLEARTEXT` and `IMAP_TYPE_SASL` are bit flags describing authentication categories.
- `IMAP_TYPE_NONE` and `IMAP_TYPE_ANY` provide common combined values.
- `extern const struct Curl_protocol Curl_protocol_imap;` is the protocol registration symbol when IMAP is enabled.

## Control Flow
- There is no runtime control flow in the header.
- Its main effect is compile-time: callers can test or set IMAP auth-type bits, and the build can link against `Curl_protocol_imap`.

## Dependencies
- The header includes `curl_setup.h` for core configuration and basic types.
- It relies on `struct Curl_protocol` being visible to including translation units through the broader include graph.

## Integration Points
- `imap.c` consumes the auth-type flags in `imap_parse_url_options()` and stores them in `imap_conn.preftype`.
- Protocol registration code elsewhere can reference `Curl_protocol_imap` through this header without seeing IMAP internals.

## Risks
- The header intentionally exposes very little; misuse is mostly limited to incorrect interpretation of the auth bitmask.
- Because `struct Curl_protocol` is not declared here directly, include-order assumptions matter for translation units that consume the extern.

## Test/Build Signals
- `Curl_protocol_imap` is only declared when `CURL_DISABLE_IMAP` is not defined.
- The header guard `HEADER_CURL_IMAP_H` and small surface area indicate it is intended as a stable internal interface rather than a large API contract.
