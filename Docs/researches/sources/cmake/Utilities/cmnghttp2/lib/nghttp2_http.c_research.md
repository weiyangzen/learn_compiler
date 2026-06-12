# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_http.c

## Purpose
This file enforces HTTP-over-HTTP/2 message rules on incoming headers and data. It validates pseudo-header ordering and presence, checks request and response semantics, tracks per-stream HTTP state flags, parses `content-length`, and interprets the RFC 9218 `priority` field into nghttp2's internal extended priority representation.

## Important APIs/Data Structures
- Main entry points: `nghttp2_http_on_header`, `nghttp2_http_on_request_headers`, `nghttp2_http_on_response_headers`, `nghttp2_http_on_trailer_headers`, `nghttp2_http_on_remote_end_stream`, `nghttp2_http_on_data_chunk`, `nghttp2_http_record_request_method`, `nghttp2_http_parse_priority`.
- Uses `nghttp2_stream` fields heavily: `http_flags`, `status_code`, `content_length`, `recv_content_length`, `flags`, `stream_id`, and `http_extpri`.
- Uses `nghttp2_frame` type and `nghttp2_hd_nv` header representation.
- Internal helpers: `parse_uint`, `check_pseudo_header`, `expect_response_body`, request/response-specific header handlers, `check_scheme`, `lws`, and a local authority validator.

## Control Flow
- `nghttp2_http_on_header` is the main dispatcher:
  - Validates the header name with `nghttp2_check_header_name`.
  - Applies token-specific value validation, including stricter RFC 9113 whitespace rules unless the stream disables them.
  - Converts invalid regular headers into ignorable outcomes, but rejects invalid pseudo-headers hard.
  - Routes to request handling for servers and `PUSH_PROMISE`, or response handling for clients receiving response headers.
- `http_request_on_header` tracks required pseudo-headers, special-cases `HEAD`, `CONNECT`, `OPTIONS`, and `:protocol`, rejects connection-specific headers, parses `content-length`, and optionally parses `priority`.
- `http_response_on_header` enforces `:status`, rejects `101`, handles special `content-length` rules for informational, `204`, and successful `CONNECT` responses, and rejects connection-specific headers.
- `nghttp2_http_on_request_headers` checks final request completeness:
  - Extended `CONNECT` requires `:method=CONNECT`, `:authority`, and `:protocol`, but forbids `:scheme` and `:path`.
  - Regular requests require `:method`, `:path`, `:scheme`, and either `:authority` or `host`, and validate `:path` according to scheme and method.
  - For `PUSH_PROMISE`, it clears response-related state after reusing request parsing fields.
- `nghttp2_http_on_response_headers` handles interim `1xx` responses by resetting expectation state, then normalizes final response body expectations.
- `nghttp2_http_on_data_chunk` and `nghttp2_http_on_remote_end_stream` enforce content-length accounting and disallow body bytes while a final response is still pending.
- `nghttp2_http_parse_priority` uses `sfparse` to parse dictionary members `u` and `i`, updates a copy of the destination priority, and commits only if the whole parse succeeds.

## Dependencies
- Includes `nghttp2_http.h`, standard C headers, `nghttp2_hd.h`, `nghttp2_helper.h`, `nghttp2_extpri.h`, and `sfparse.h`.
- Relies on token values and stream/session/frame definitions from other nghttp2 internals.
- Uses helper validators from `nghttp2_helper.c` plus `nghttp2_extpri_*` conversion helpers.

## Integration Points
- Invoked from the session receive path whenever header fields, trailers, DATA, or END_STREAM are processed.
- Mutates stream state that later logic uses for HTTP messaging checks and application callbacks.
- Extended priority parsing feeds `stream->http_extpri`, which later scheduling or priority-update logic can consume.
- The `record_request_method` helper is used when the library needs method hints before full header validation is complete.

## Risks
- The module mixes protocol validation with compatibility exceptions; changing an `IGN` vs hard-error path can create interop regressions.
- State is encoded in bit flags on `nghttp2_stream`, so missing one flag update can cascade into later validation failures.
- `content-length` handling is subtle for `HEAD`, `CONNECT`, `204`, `304`, and informational responses.
- The local authority character table intentionally differs from the generic one in `nghttp2_helper.c` for server-side and push validation, so unifying them would change semantics.
- Priority parsing is tolerant of unknown dictionary keys but strict about known key types and ranges; callers must preserve that contract.

## Test/Build Signals
- Compilation depends on many internal type definitions, so interface drift across session, stream, frame, and token code should fail quickly.
- High-value tests are HTTP request/response validation suites, malformed pseudo-header order cases, CONNECT and extended CONNECT cases, trailer validation, content-length mismatch tests, and structured-field priority parsing tests.
- Assertions are sparse; most failures surface as explicit negative error codes rather than crashes.
