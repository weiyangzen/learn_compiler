# Research: sources/cmake/Utilities/cmcurl/lib/http.h

## Purpose
`http.h` is the internal API definition for libcurl's HTTP protocol layer. It declares request methods, version-negotiation state, request/response helper objects, header and auth utilities, request/response write callbacks, and protocol limits used by `http.c` and related modules.

## Important APIs/data structures
- `Curl_HttpReq`: internal request-method enum (`GET`, `POST`, form/mime POST variants, `PUT`, `HEAD`).
- HTTP version masks:
  - `CURL_HTTP_V1x`
  - `CURL_HTTP_V2x`
  - `CURL_HTTP_V3x`
  - `typedef unsigned char http_majors`
- `struct http_negotiation`: tracks wanted/allowed/preferred versions, HTTP/2 upgrade/prior-knowledge options, HTTP/0.9 acceptance, and HTTP/1.0 forcing.
- Core protocol functions:
  - `Curl_http_neg_init`
  - `Curl_http_setup_conn`
  - `Curl_http`
  - `Curl_http_done`
  - `Curl_http_doing_pollset`
  - `Curl_http_perform_pollset`
  - `Curl_http_write_resp`
  - `Curl_http_write_resp_hd`
  - `Curl_http_write_resp_hds`
- Header/auth helpers:
  - `Curl_compareheader`
  - `Curl_copy_header_value`
  - `Curl_checkProxyheaders`
  - `Curl_add_timecondition`
  - `Curl_add_custom_headers`
  - `Curl_dynhds_add_custom`
  - `Curl_http_to_fold`
  - `Curl_http_input_auth`
  - `Curl_http_output_auth`
  - `Curl_http_auth_act`
  - `Curl_http_follow`
  - `Curl_http_decode_status`
- Message helpers:
  - `struct httpreq`
  - `struct http_resp`
  - `Curl_http_req_make`, `Curl_http_req_make2`, `Curl_http_req_free`
  - `Curl_http_req_to_h2`

## Control flow
The header defines two complementary flows. First is the live transfer flow: setup connection, construct/send request, parse/write response headers and body, then finalize. Second is the message-object flow: build a `httpreq`, transform it for HTTP/2 header semantics, or represent a parsed response through `http_resp`.

The constants encode important behavioral decisions in the implementation:
- `MAX_INITIAL_POST_SIZE` limits unconditional early upload.
- `EXPECT_100_THRESHOLD` controls automatic `Expect: 100-continue`.
- `MAX_HTTP_RESP_HEADER_SIZE` and `MAX_HTTP_RESP_HEADER_COUNT` bound response-header resource usage.
- `CURLAUTH_PICKNONE` distinguishes actively selecting "no auth" from simply not having a scheme selected.

## Dependencies
- `curl_setup.h`, `bufq.h`, and `dynhds.h`.
- Forward declarations for `Curl_protocol`, `Curl_easy`, `connectdata`, `dynbuf`, `easy_pollset`, `CURLU`, and dynamic header structures.

## Integration points
- Included by `http.c` and other protocol helpers that need shared types or limits.
- `struct httpreq` and `struct http_resp` are the bridge between text-based HTTP/1.x handling and structured header processing for newer protocols.
- Pseudo-header constants (`:method`, `:scheme`, `:authority`, `:path`, `:status`) expose the interface boundary to HTTP/2/HTTP/3 style transports.

## Risks
- The header carries many behavior-defining limits; callers that assume different thresholds will diverge from the actual engine.
- The request/response helper structs own dynamic strings and header containers, so lifecycle discipline matters.
- Feature guards can hide large parts of the live protocol API while leaving some helper declarations always available.

## Test/build signals
- `CURL_DISABLE_HTTP` removes the main protocol implementation but not all helper declarations.
- Version-mask and threshold constants are strong regression-test anchors because they directly shape runtime behavior.
- The presence of HTTP/2 pseudo-header helpers signals cross-protocol tests should verify header filtering and lowercase normalization.
