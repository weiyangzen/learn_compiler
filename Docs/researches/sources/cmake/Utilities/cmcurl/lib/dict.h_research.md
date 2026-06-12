# Research: sources/cmake/Utilities/cmcurl/lib/dict.h

## Purpose
Declares the DICT protocol registration symbol when DICT support is enabled.

## Important APIs/data structures
- `extern const struct Curl_protocol Curl_protocol_dict;`

## Control flow
- No runtime logic in the header.

## Dependencies
- `CURL_DISABLE_DICT` feature gate.
- Backed by [`dict.c`](sources/cmake/Utilities/cmcurl/lib/dict.c).

## Integration points
- Included by protocol registration or dispatch code that needs the DICT handler symbol.

## Risks
- Symbol disappears when DICT is disabled.

## Test/build signals
- Feature gating at compile time is the main build signal.
