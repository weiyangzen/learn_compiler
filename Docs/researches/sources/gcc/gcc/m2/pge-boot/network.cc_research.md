# Research: sources/gcc/gcc/m2/pge-boot/network.cc

## Purpose
Provides a minimal Modula-2 bootstrap wrapper around host byte-order conversion routines.

## Important APIs/data structures
- `network_htons(short unsigned int s)`: returns `htons(s)`.
- `network_htonl(unsigned int s)`: returns `htonl(s)`.

## Control flow
- Each function is a single-step forwarder from the exported wrapper name to the host libc networking primitive.

## Dependencies
- Includes `Gnetwork.h`, `config.h`, and `system.h`.
- Depends on the host networking declarations that `system.h` or related platform headers make available.

## Integration points
- Intended for Modula-2 code that needs endian conversion without directly including C socket headers.
- Follows the same bridge pattern as other `m2/pge-boot` wrappers.

## Risks
- Very small surface area, but portability still depends on the correct network header set being available through GCC host configuration.
- No `ntohs`/`ntohl` wrappers are present in this file, so consumers only get host-to-network conversions here.

## Test/build signals
- Build signal is simple: the translation unit must compile on hosts where `htons` and `htonl` are visible through the configured system headers.
- Runtime correctness is easy to validate with endian round-trip tests, though none are embedded here.
