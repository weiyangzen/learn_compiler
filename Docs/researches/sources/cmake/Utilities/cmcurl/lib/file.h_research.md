# Research: sources/cmake/Utilities/cmcurl/lib/file.h

## Purpose
Declares the `file://` protocol registration symbol when file protocol support is enabled.

## Important APIs/data structures
- `extern const struct Curl_protocol Curl_protocol_file;`

## Control flow
- No runtime logic in the header.

## Dependencies
- `CURL_DISABLE_FILE` feature gate.
- Implementation in [`file.c`](sources/cmake/Utilities/cmcurl/lib/file.c).

## Integration points
- Included by protocol dispatch/registration code that needs the file-protocol handler.

## Risks
- Symbol is absent when file support is disabled.

## Test/build signals
- Compile-time feature gating is the primary build signal.
