# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_http.h

## Purpose
This header defines the internal HTTP validation interface used by nghttp2's session receive path to enforce HTTP/2 message semantics on streams.

## Important APIs/Data Structures
- Declares:
  - `nghttp2_http_on_header`
  - `nghttp2_http_on_request_headers`
  - `nghttp2_http_on_response_headers`
  - `nghttp2_http_on_trailer_headers`
  - `nghttp2_http_on_remote_end_stream`
  - `nghttp2_http_on_data_chunk`
  - `nghttp2_http_record_request_method`
  - `nghttp2_http_parse_priority`
- Depends on `nghttp2_session`, `nghttp2_stream`, `nghttp2_frame`, and `nghttp2_hd_nv`.

## Control Flow
- The header itself has no runtime logic; it declares the validation lifecycle:
  - per-header processing,
  - end-of-header-block request/response checks,
  - trailer checks,
  - DATA and END_STREAM checks,
  - and request-method recording or priority parsing helpers.

## Dependencies
- Includes public `nghttp2/nghttp2.h` plus internal `nghttp2_session.h` and `nghttp2_stream.h`.
- The `nghttp2_http_parse_priority` declaration depends on `nghttp2_extpri` being visible through transitive includes.

## Integration Points
- Session code should call these hooks in receive order to keep `nghttp2_stream` HTTP state coherent.
- Consumers depend on the documented return convention where protocol violations are negative error codes and successful validations return `0`.
- The split between per-header and post-header-block validation allows stream state to accumulate during decoding.

## Risks
- This interface is tightly coupled to internal stream/session structs; signature or include changes can ripple through large parts of the HTTP receive pipeline.
- Because several functions return plain `-1` instead of nghttp2 enum codes, callers must already know which hooks are boolean-style validators and which propagate library errors.

## Test/Build Signals
- Compile-time validation is strong because the declarations are used by core session code.
- Runtime confidence depends on header parser and stream lifecycle tests that exercise the full call sequence declared here.
