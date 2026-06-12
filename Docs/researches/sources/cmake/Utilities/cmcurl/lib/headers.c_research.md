# Research: sources/cmake/Utilities/cmcurl/lib/headers.c

## Purpose
`headers.c` implements libcurl's in-memory response-header collection layer for the headers API. It stores parsed header lines from HTTP-family transfers, exposes lookup/iteration entry points (`curl_easy_header`, `curl_easy_nextheader`), and wires itself into the client-writer chain so headers are captured as they are delivered to the application.

## Important APIs/data structures
- `struct Curl_header_store`: internal node type holding one stored header, its request index, header-origin bitmask, and an inline raw buffer split into `name` and `value`.
- `curl_easy_header()`: public lookup API that finds the Nth occurrence of a named header for a specific request number and origin mask.
- `curl_easy_nextheader()`: public iterator that walks stored headers through the node anchor saved in `struct curl_header`.
- `Curl_headers_push()`: validates and stores one complete header line before user callbacks run.
- `Curl_headers_init()` / `Curl_headers_cleanup()`: install the collector writer and free the per-transfer header list.
- `hds_cw_collect_write()`: writer callback that intercepts `CLIENTWRITE_HEADER` traffic and maps client-write flags to `CURLH_*` origin flags.

## Control flow
Initialization is lazy. `Curl_headers_init()` only installs the collector when the active connection scheme belongs to `PROTO_FAMILY_HTTP`, and it avoids double-installation by checking the writer name. Once installed, `hds_cw_collect_write()` sees header writes, skips status lines, computes the logical origin (`normal`, `1xx`, `CONNECT`, `trailer`), calls `Curl_headers_push()`, then forwards the write downstream.

`Curl_headers_push()` trims line endings, rejects malformed lines and bare separators, enforces `MAX_HTTP_RESP_HEADER_COUNT`, copies the raw header into one allocation, splits it into name/value with `namevalue()`, and appends the node to `data->state.httphdrs`. Request scoping comes from `data->state.requests`, so redirects/auth retries can be queried separately later.

Lookups are two-pass for correctness. `curl_easy_header()` first counts matching occurrences for a name/origin/request triple, then either returns the last hit directly or rescans to locate the requested index. `curl_easy_nextheader()` walks from either the list head or a prior anchor, then recomputes occurrence count and per-name index so the returned `struct curl_header` includes stable `amount` and `index` metadata.

## Dependencies
- `urldata.h` for `Curl_easy` state fields such as `httphdrs`, `prevhead`, and `requests`.
- `sendf.h` and the client-writer framework for `Curl_cwriter_*`.
- `curl_trc.h` for tracing.
- `headers.h` for structure declarations and feature gating.
- HTTP response limits indirectly depend on `MAX_HTTP_RESP_HEADER_COUNT`.

## Integration points
- Installed from `Curl_http()` in `http.c` before a request is sent.
- Consumes `CLIENTWRITE_*` streams produced during response parsing.
- Stores results for the public headers API, including trailer and CONNECT/1xx scoping.
- Uses the transfer state list in `Curl_easy`, so cleanup must run when request state is torn down.

## Risks
- Header storage is append-only until cleanup; long redirect/auth chains can retain many entries within the configured cap.
- Parsing depends on complete header lines with CR/LF terminators; malformed or folded inputs can become `CURLE_WEIRD_SERVER_REPLY`.
- The public iterator relies on saved list-node anchors; misuse after cleanup would invalidate them, so lifetime is tightly coupled to transfer state.

## Test/build signals
- Entire implementation is compiled only when both HTTP and the headers API are enabled; otherwise stub macros/functions are used.
- Collector installation is restricted to HTTP-family protocols.
- Trace logging in `hds_cw_collect_write()` is a useful runtime signal for tests that assert header capture order and origin tagging.
