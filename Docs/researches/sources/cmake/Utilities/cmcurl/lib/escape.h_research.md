# Research: sources/cmake/Utilities/cmcurl/lib/escape.h

## Purpose
Declares internal URL-decoding and hex-formatting helpers and the `urlreject` policy enum used by protocol parsers.

## Important APIs/data structures
- `enum urlreject`: `REJECT_NADA`, `REJECT_CTRL`, `REJECT_ZERO`.
- `Curl_urldecode(...)`
- `Curl_hexencode(...)`
- `Curl_hexbyte(...)`

## Control flow
- No runtime logic in the header.

## Dependencies
- Backed by [`escape.c`](sources/cmake/Utilities/cmcurl/lib/escape.c).

## Integration points
- Included by protocol and resolver code that needs stricter-than-public decoding behavior.

## Risks
- Enum values intentionally start at `2` so misuse with boolean literals trips a debug assert in the implementation.

## Test/build signals
- The enum contract is security-relevant because callers choose whether control or NUL bytes are permitted.
