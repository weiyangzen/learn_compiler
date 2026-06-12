# Research: sources/cmake/Utilities/cmcurl/lib/http1.c

## Purpose
`http1.c` implements a small HTTP/1 request parser and serializer around libcurl's internal `httpreq` representation. It is used to incrementally parse request lines and headers from raw bytes and to render a normalized HTTP/1 request head back into a dynamic buffer.

## Important APIs/Data Structures
- `struct h1_req_parser`: holds incremental parse state, including the partially built `struct httpreq *req`, a `dynbuf` scratch area for split lines, current line pointer/length, maximum accepted line length, and a `done` flag.
- `Curl_h1_req_parse_init()` and `Curl_h1_req_parse_free()`: initialize and release parser-owned state.
- `Curl_h1_req_parse_read()`: the main incremental parser. It consumes bytes, accumulates full lines, creates the request object from the start line, adds header lines, and stops at the empty line terminating the header block.
- `Curl_h1_req_write_head()`: serializes a built `httpreq` back into request-line plus headers plus final CRLF.
- Internal helpers `trim_line()`, `detect_line()`, `next_line()`, and `start_req()` implement line handling and request-target interpretation.

## Control Flow
- Parsing is byte-stream oriented. `Curl_h1_req_parse_read()` loops until `parser->done` or until it needs more data.
- `next_line()` either finds a newline in the current input or appends bytes into `parser->scratch` until a full line arrives.
- `trim_line()` strips `\n` and optionally `\r`; strict mode rejects malformed line endings or empty lines in invalid positions.
- The first complete line is interpreted by `start_req()`, which splits `"METHOD TARGET HTTP_VERSION"` and maps the target into one of RFC 9112's forms: origin-form, absolute-form, authority-form for `CONNECT`, or asterisk-form.
- Absolute-form targets are re-parsed with the URL API when they look like absolute URLs; otherwise the code falls back to direct scheme/authority/path construction.
- Subsequent non-empty lines are appended to `req->headers` with `Curl_dynhds_h1_add_line()`. An empty line marks parse completion.
- Serialization is straightforward: `Curl_h1_req_write_head()` formats the request line, dumps headers through `Curl_dynhds_h1_dprint()`, and appends the terminating blank line.

## Dependencies
- Internal HTTP request model from `http.h` and `urldata.h`.
- URL parsing helpers from `urlapi-int.h`.
- Dynamic buffer utilities through `curlx_dyn_*`.
- Header storage via `Curl_dynhds_h1_add_line()` and `Curl_dynhds_h1_dprint()`.

## Integration Points
- The parser is embedded in the HTTP/2 stream context (`struct h2_stream_ctx` in `http2.c`) to translate request metadata into HTTP/2 submission state.
- Callers supply `scheme_default` and `custom_method`, so this parser can be reused in contexts that need protocol defaults or nonstandard method matching.
- The serializer feeds request heads into other transports or upgrade paths that still need an HTTP/1 wire representation.

## Risks
- Strictness is option-driven. Non-strict parsing intentionally tolerates cases like missing `\r`, so correctness depends on callers choosing the right mode.
- `H1_MAX_URL_LEN` caps absolute-form URL parsing through a temporary stack buffer; overly long request targets fail early.
- The request line splitter scans backward for the final space because URLs may contain spaces in non-strict mode. That is pragmatic but leaves behavior dependent on input shape.
- Header completeness is inferred solely from the empty line; malformed or truncated streams can leave partially populated `httpreq` objects.

## Test/Build Signals
- Compiled only when `CURL_DISABLE_HTTP` is not set.
- Uses libcurl's internal URL API and header/dynbuf primitives, so build breakage here usually indicates upstream structure/API drift rather than standalone logic errors.
- Error mapping is explicit: malformed syntax becomes `CURLE_URL_MALFORMAT`, incomplete lines use `CURLE_AGAIN` internally and are normalized to `CURLE_OK` for incremental callers.
