# Research: sources/cmake/Utilities/cmcurl/lib/headers.h

## Purpose
`headers.h` is the internal contract for libcurl's header-collection subsystem. It defines the per-header storage node and the initialization/push/cleanup entry points used by the HTTP code path to back the public headers API.

## Important APIs/data structures
- `struct Curl_header_store`: intrusive list node with:
  - `node`: linkage into `data->state.httphdrs`.
  - `name` / `value`: pointers into `buffer`.
  - `request`: request sequence number so redirects/retries can be queried independently.
  - `type`: origin bits derived from `CURLH_*`.
  - `buffer[1]`: inline raw header storage.
- `Curl_headers_init(struct Curl_easy *data)`: installs header collection for a transfer.
- `Curl_headers_push(...)`: stores one full header line.
- `Curl_headers_cleanup(struct Curl_easy *data)`: frees stored headers.

## Control flow
The header file defines a simple lifecycle: initialize collection for a transfer, push headers as they arrive, then cleanup the list. The actual interception logic lives in `headers.c`, but the API shape makes the intended sequencing explicit.

The `#else` branch is also important control flow: when HTTP support or the headers API is disabled, all entry points collapse to harmless macros returning success or no-oping. That lets call sites such as `http.c` remain unconditional while compile-time feature selection strips the implementation.

## Dependencies
- `curl_setup.h` for feature macros and core types.
- Forward reliance on `Curl_easy`, `Curl_llist_node`, and curl error codes via transitive includes.

## Integration points
- Included by `headers.c` for implementation.
- Included by HTTP request/response code so header collection can be initialized and populated during protocol handling.
- The `type` field matches public header-origin semantics (`CURLH_HEADER`, `CURLH_TRAILER`, `CURLH_CONNECT`, `CURLH_1XX`, `CURLH_PSEUDO`), making this structure the bridge between transport parsing and user-visible header queries.

## Risks
- `buffer[1]` means callers must allocate the node with enough trailing space; the structure is intentionally variable-sized.
- The structure stores pointers into its own inline buffer, so any code that mutates that buffer layout after parsing would corrupt `name`/`value`.
- The no-op macros in disabled builds can hide missing behavior if a caller expects collection to occur unconditionally.

## Test/build signals
- Feature guards are the main build signal: `!CURL_DISABLE_HTTP` and `!CURL_DISABLE_HEADERS_API` determine whether real code exists.
- The stubbed macro path is explicitly designed to keep non-header-aware builds linkable without special-case call sites.
