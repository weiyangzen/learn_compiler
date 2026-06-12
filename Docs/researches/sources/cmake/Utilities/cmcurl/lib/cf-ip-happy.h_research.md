# Research: sources/cmake/Utilities/cmcurl/lib/cf-ip-happy.h

## Purpose
Defines the public contract for the Happy Eyeballs IP setup filter and the transport-specific factory callback signature used to create concrete IP-connect subfilters.

## Important APIs/Data Structures
- `typedef CURLcode cf_ip_connect_create(...)` declares the callback used by Happy Eyeballs to create one address-specific connection filter chain.
- The callback contract is explicit: it must use only the supplied address, support non-blocking connect, and be suitable for racing multiple attempts.
- `CURLcode cf_ip_happy_insert_after(struct Curl_cfilter *cf_at, struct Curl_easy *data, uint8_t transport);` is the public insertion helper.
- `extern struct Curl_cftype Curl_cft_ip_happy;` exports the filter type object.

## Control Flow
- The header itself has no runtime behavior.
- At integration time, generic setup code calls `cf_ip_happy_insert_after()` to place the Happy Eyeballs filter into the chain.
- The inserted filter later invokes a `cf_ip_connect_create` callback repeatedly to build attempt-specific socket/transport subfilters.

## Dependencies
- Includes `curl_setup.h` and forward-declares connection, address, cfilter, and easy-handle types.
- Depends conceptually on `Curl_sockaddr_ex` and `connectdata`, but keeps them opaque at the declaration layer.

## Integration Points
- Bridges generic connection setup and transport-specific socket filter factories.
- Used by `connect.c` and implemented by `cf-ip-happy.c`.
- Forms the API contract that `cf-socket.h` transport creators must satisfy so they can be raced safely.

## Risks
- The callback contract is stronger than the type signature suggests; a creator that accidentally consults global DNS state or blocks would break Happy Eyeballs semantics.
- Because transport is a raw `uint8_t`, unsupported or mismatched values are only caught by implementation-side dispatch.

## Test/Build Signals
- Build-time validation is mostly type compatibility across the connection stack.
- Runtime validation comes from whether inserted subfilters behave correctly under non-blocking multi-attempt connection races.
