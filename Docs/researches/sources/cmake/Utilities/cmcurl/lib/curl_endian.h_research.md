# Research: sources/cmake/Utilities/cmcurl/lib/curl_endian.h
## Purpose
Declares small byte-order conversion helpers used by binary parsers inside curl. It centralizes the limited endian utility surface instead of scattering ad hoc shift code.

## Important APIs/Data Structures
The header declares `Curl_read16_le()`, `Curl_read32_le()`, and `Curl_read16_be()`. No structs or enums are defined here.

## Control Flow
There is no runtime logic in the header. Callers include it to gain access to the conversion helpers implemented in `curl_endian.c`.

## Dependencies
The header is self-contained except for the include guard. It depends only on standard integer promotion rules in the implementation.

## Integration Points
Any binary parser in curl that needs endian-stable decoding can depend on this header. It is especially useful in authentication and framing code where raw network bytes must be interpreted consistently.

## Risks
The API surface is intentionally narrow, so callers needing 64-bit or additional big-endian helpers must implement them elsewhere. That can fragment endian handling if not kept consistent.

## Test/Build Signals
There are no feature flags here. Tests should assert the mapping from byte arrays to integer values and ensure callers do not assume hidden bounds checking.
