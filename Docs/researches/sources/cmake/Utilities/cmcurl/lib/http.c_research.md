# Research: sources/cmake/Utilities/cmcurl/lib/http.c

## Purpose
`http.c` is libcurl's core HTTP/RTSP protocol engine for request construction, authentication negotiation, response-header parsing, redirect handling, protocol upgrades, request/response helper objects, and the exported `Curl_protocol_http` vtable. It is the largest integration hub in this file set.

## Important APIs/data structures
- Connection/request setup:
  - `Curl_http_neg_init`
  - `Curl_http_setup_conn`
  - `Curl_http_method`
  - `Curl_http`
  - `Curl_http_done`
- Authentication:
  - `Curl_http_output_auth`
  - `Curl_http_input_auth`
  - `Curl_http_auth_act`
- Header utilities:
  - `Curl_compareheader`
  - `Curl_copy_header_value`
  - `Curl_add_timecondition`
  - `Curl_add_custom_headers`
  - `Curl_dynhds_add_custom`
  - `Curl_bump_headersize`
- Response ingestion:
  - `Curl_http_write_resp`
  - `Curl_http_write_resp_hd`
  - `Curl_http_write_resp_hds`
  - `Curl_http_decode_status`
- Redirects and helper objects:
  - `Curl_http_follow`
  - `Curl_http_req_make`, `Curl_http_req_make2`, `Curl_http_req_free`
  - `Curl_http_req_to_h2`
  - `Curl_http_resp_make`, `Curl_http_resp_free`

## Control flow
The outbound path starts in `Curl_http()`. It resets header parsing state, ensures per-transfer header collection is installed, determines the method, builds the `Host:` header, sets up proxy/server authentication headers, configures the upload reader and resume/range state, selects the request HTTP version, and appends request sections in order to a dynamic buffer. It then hands the assembled request to `Curl_req_send()`. Content-related logic includes chunked transfer selection, `Content-Length`, default form content type, and automatic `Expect: 100-continue` for large or indeterminate uploads.

Authentication is a full sub-state machine. `Curl_http_input_auth()` parses `WWW-Authenticate` / `Proxy-Authenticate` values into availability flags and scheme-specific state. After headers are received, `Curl_http_auth_act()` decides whether to retry with a selected scheme, force HTTP/1.1 for NTLM, rewind the upload stream, or surface `CURLE_HTTP_RETURNED_ERROR`.

Inbound processing flows through `Curl_http_write_resp()` -> `Curl_http_write_resp_hds()` -> `http_parse_headers()`. The parser buffers partial lines, unfolds obsolete folded headers, validates the status line, dispatches header-specific handlers (`Content-Length`, `Location`, `Set-Cookie`, STS, transfer coding, auth challenges, etc.), writes headers to the client, and enforces cumulative header-size limits. End-of-header processing in `http_on_response()` handles 1xx responses, 101 upgrades to HTTP/2 or WebSocket, missing end-of-message indicators, final auth decisions, error-while-uploading logic, and body-size determination.

The helper constructors near the end (`Curl_http_req_make*`, `Curl_http_req_to_h2`, `Curl_http_resp_make`) provide a reusable representation of core HTTP messages independent of the text parser. The HTTP/2 transformation specifically removes or rewrites fields that are illegal or special under RFC 9113.

## Dependencies
- Broad protocol surface: auth backends, cookies, MIME/form data, alt-svc, HSTS, HTTP/2, WebSocket, proxies, content encoding, URL parsing, connection filters, progress, and send/receive machinery.
- `hostip.h` for resolver-related constants only indirectly within this file set.
- `headers.h` for response-header collection.
- `dynhds.h`, `bufref.h`, and dynamic-buffer helpers for message assembly.

## Integration points
- Called by the generic transfer engine through `Curl_protocol_http`.
- Feeds the public header API by calling `Curl_headers_init()` and writing header data through `Curl_client_write`.
- Integrates with HSTS (`Curl_hsts_parse`), cookies (`Curl_cookie_add`), Alt-Svc (`Curl_altsvc_parse`), auth backends, and HTTP/2/WebSocket upgrade paths.
- Redirect logic rewrites transfer state and coordinates with upload rewinding.

## Risks
- This file is heavily stateful; correctness depends on many `data->state`, `data->req`, and `conn->bits` fields remaining synchronized across retries, redirects, auth round-trips, and upgrades.
- Compile-time feature variability is high, so behavior changes materially across builds.
- Header parsing must handle malformed servers, folded lines, HTTP/0.9 compatibility, and conflicting `Content-Length`/`Transfer-Encoding` combinations without desynchronizing the stream.
- Upload error handling is subtle around `Expect: 100-continue`, rewinding, and auth probes.

## Test/build signals
- `CURL_DISABLE_HTTP` removes nearly all real behavior.
- Many optional blocks are feature-gated: proxy, digest/NTLM/SPNEGO/Bearer/AWS auth, MIME/form, cookies, HSTS, Alt-Svc, HTTP/2, HTTP/3, WebSocket, RTSP.
- Built-in observable behaviors include forced HTTP/1.1 for NTLM, `Expect: 100-continue` thresholding, header-size limit failures, 1xx/101 handling, and explicit debug/info logging on many branches.
