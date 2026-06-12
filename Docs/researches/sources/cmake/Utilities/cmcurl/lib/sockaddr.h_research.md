# Research: sources/cmake/Utilities/cmcurl/lib/sockaddr.h

## Purpose
Provides a curl-owned socket-address storage wrapper that can safely hold multiple sockaddr variants behind a single type.

## Important APIs/Data Structures
- `struct Curl_sockaddr_storage` contains a `union` over `sockaddr`, `sockaddr_in`, optional `sockaddr_in6`, and either native `sockaddr_storage` or a fallback byte buffer.
- The fallback `cbuf[256]` keeps older platforms usable when `struct sockaddr_storage` is unavailable.

## Control Flow
- This header has no executable control flow.
- Its role is structural: callers allocate one object and reinterpret the union member appropriate to the active address family.

## Dependencies
- Pulls platform socket type definitions through `curl_setup.h`.
- Conditional members depend on `USE_IPV6` and `HAVE_STRUCT_SOCKADDR_STORAGE`.

## Integration Points
- Shared utility type for socket-handling code that needs storage large enough for platform-dependent address structs.
- Reduces direct dependency on libc feature variability in higher-level networking code.

## Risks
- Any caller casting to the wrong union member can still misinterpret memory; the header only standardizes storage size, not semantic validation.
- The fallback fixed-size buffer assumes 256 bytes is large enough for supported platforms.

## Test/Build Signals
- Important build signals are `USE_IPV6` and `HAVE_STRUCT_SOCKADDR_STORAGE`.
- No tests or runtime assertions appear here.
