# Research: sources/cmake/Utilities/cmcurl/lib/protocol.h

## Purpose
`protocol.h` defines libcurl's internal protocol abstraction. It specifies the handler vtable used by transfer state machines, the scheme metadata model, protocol-family constants, default ports, and behavioral option flags.

## Important APIs/Data Structures
- `struct Curl_protocol` is the per-protocol vtable. It includes connection setup, connect/doing/do-more hooks, pollset hooks for multi mode, disconnect, response-write interceptors, dead-connection checks, connection attach, and redirect-follow policy.
- `struct Curl_scheme` describes a URL scheme name, its handler pointer, protocol bit, family bit, flags, and default port.
- `followtype` distinguishes no-follow, fake follow, retry, and real redirect handling.
- Numerous protocol and feature flags are defined, including `CURLPROTO_*` bits, `PROTO_FAMILY_*` groups, and `PROTOPT_*` behavior modifiers.
- `Curl_get_scheme` and `Curl_getn_scheme` are the lookup APIs, with external declarations for all static scheme records.

## Control Flow
- The header defines the control points the transfer engine expects from each protocol implementation:
  setup connection metadata, perform or continue protocol connect, start requests, optionally provide specialized pollsets, process writes, and clean up at disconnect or redirect.

## Dependencies
- Depends on `curl_setup.h`, `struct Curl_easy`, `struct connectdata`, and `struct easy_pollset`.
- Consumers also depend on shared protocol bit definitions from the public/libcurl-facing layers.

## Integration Points
- Every protocol implementation populates a `struct Curl_protocol` instance matching this contract.
- `protocol.c` instantiates `struct Curl_scheme` records declared here.
- Connection and transfer code depend on these fields to stay generic across HTTP, POP3, RTSP, LDAP, and other protocols.

## Risks
- This is a high-fanout interface: field additions or semantic changes affect every protocol handler.
- Many hooks are optional, so callers must carefully honor `NULL` behavior and fallback semantics.
- The flag space mixes public protocol bits and internal-only extensions above the older API mask; mistakes here can break compatibility or internal routing.

## Test/Build Signals
- Strong compile-time signal: all protocol handlers must match this structure definition.
- Runtime coverage is broad because every transfer path eventually uses this abstraction.
