# Research: sources/cmake/Utilities/cmcurl/lib/http1.h

## Purpose
`http1.h` declares the internal HTTP/1 request parsing and formatting interface used inside cmcurl/libcurl. It defines the parser state container, parse-mode flags, and the public entry points implemented in `http1.c`.

## Important APIs/Data Structures
- `H1_PARSE_OPT_NONE` and `H1_PARSE_OPT_STRICT`: parser behavior flags, with strict mode enforcing CRLF and malformed-line rejection.
- `H1_PARSE_DEFAULT_MAX_LINE_LEN`: default cap derived from `DYN_HTTP_REQUEST`.
- `struct h1_req_parser`: contains the produced `struct httpreq *`, scratch `dynbuf`, current line metadata, maximum line length, and `done` state.
- `Curl_h1_req_parse_init()`, `Curl_h1_req_parse_free()`, `Curl_h1_req_parse_read()`: lifecycle and incremental parsing API.
- `Curl_h1_req_dprint()` and `Curl_h1_req_write_head()`: request formatting declarations.

## Control Flow
- This header does not implement behavior, but its API shape implies a lifecycle of init -> repeated read calls -> free.
- `Curl_h1_req_parse_read()` is designed for streaming input because it accepts a buffer, returns bytes consumed, and keeps parser state in the struct between calls.
- `Curl_h1_req_write_head()` takes an already built `httpreq`, so parsing and serialization are deliberately decoupled.

## Dependencies
- Requires `curl_setup.h` and, when HTTP is enabled, `bufq.h` plus `http.h`.
- Exposes `struct httpreq` and `struct dynbuf` usage from other internal subsystems.

## Integration Points
- Consumers include HTTP protocol code that needs to convert raw request bytes into libcurl's internal request model or emit internal requests back to wire format.
- `http2.c` directly embeds `struct h1_req_parser` in per-stream state, showing this header is part of the HTTP/1-to-HTTP/2 bridge inside the library.

## Risks
- The header exposes parser internals rather than an opaque handle, so structure layout changes can ripple into any embedding module.
- The declaration of `Curl_h1_req_dprint()` without an implementation in the inspected file set is a reminder that this API may be conditionally provided elsewhere or be a stale declaration; integration should verify linkage.

## Test/Build Signals
- Entire header content is guarded by `#ifndef CURL_DISABLE_HTTP`.
- Build-time compatibility depends on shared internal definitions from `http.h`, especially `struct httpreq` and header/dynbuf constants.
- The flag and struct design suggest unit-style incremental parsing tests are the natural validation path even though no tests are present in this subset.
