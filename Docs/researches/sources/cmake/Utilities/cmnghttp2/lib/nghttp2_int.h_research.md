# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_int.h

## Purpose
This header collects a few small internal-only definitions that do not belong in the public nghttp2 API: a generic ordering callback type and several negative internal error codes used for control flow inside the library.

## Important APIs/Data Structures
- `typedef int (*nghttp2_less)(const void *lhs, const void *rhs);`: generic comparator used by internal containers such as the priority queue.
- `nghttp2_internal_error` enum:
  - `NGHTTP2_ERR_CREDENTIAL_PENDING`
  - `NGHTTP2_ERR_IGN_HEADER_BLOCK`
  - `NGHTTP2_ERR_IGN_PAYLOAD`
  - `NGHTTP2_ERR_IGN_HTTP_HEADER`
  - `NGHTTP2_ERR_REMOVE_HTTP_HEADER`
  - `NGHTTP2_ERR_PUSH_CANCEL`

## Control Flow
- No executable logic is defined here.
- The enum values act as structured control-flow signals across parser and HTTP validation code, especially to distinguish fatal protocol errors from ignorable compatibility paths.

## Dependencies
- Includes public `nghttp2/nghttp2.h` for shared integer and error-code context.
- Protected by `HAVE_CONFIG_H` include convention like other internal headers.

## Integration Points
- `nghttp2_pq.h` uses `nghttp2_less`.
- `nghttp2_http.c` returns `NGHTTP2_ERR_IGN_HTTP_HEADER` and `NGHTTP2_ERR_REMOVE_HTTP_HEADER` to tell higher layers whether a header should be ignored or dropped without callback noise.
- Any parser or session code that wants non-public negative return codes can depend on this enum without exposing them in the public headers.

## Risks
- The documented numeric range `[-499, -100]` is part of the internal contract; adding values outside it could collide with public errors or boolean-style returns.
- Because these are internal flow signals, callers must not accidentally surface them as public user-facing errors without translation.

## Test/Build Signals
- Build failures are likely if enum names or the comparator type drift because several containers and parsers depend on them.
- Runtime checks are indirect: behavior is covered when higher-level parser and HTTP tests confirm ignore/drop semantics.
