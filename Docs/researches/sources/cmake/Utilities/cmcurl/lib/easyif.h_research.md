# Research: sources/cmake/Utilities/cmcurl/lib/easyif.h

## Purpose
Declares selected internal functions implemented in `easy.c` that other libcurl modules may call without pulling in the full public easy interface.

## Important APIs/data structures
- `Curl_senddata(struct Curl_easy *data, const void *buffer, size_t buflen, size_t *n);`
- `Curl_connect_only_attach(struct Curl_easy *data);` when websockets are enabled.
- Debug-only `curl_easy_perform_ev(struct Curl_easy *easy);`

## Control flow
- No runtime logic in the header.

## Dependencies
- Definitions live in [`easy.c`](sources/cmake/Utilities/cmcurl/lib/easy.c).

## Integration points
- Gives internal protocol or websocket code access to connect-only attachment and send helpers without going through public entry points.

## Risks
- Build gates (`CURL_DISABLE_WEBSOCKETS`, `DEBUGBUILD`) change which prototypes exist.

## Test/build signals
- Successful internal compilation across feature combinations is the main validation for this header.
