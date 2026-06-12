# Research: sources/cmake/Utilities/cmcurl/lib/multi_ev.h

## Purpose
Declares the internal interface for curl's multi-event socket bookkeeping layer, which tracks socket interests and mediates the application's socket callback contract.

## Important APIs/Data Structures
- `#define CURL_META_MEV_POLLSET "meta:mev:ps"`: metadata key used by `multi_ev.c` to cache prior pollsets on easy handles or connections.
- `struct curl_multi_ev { struct Curl_hash sh_entries; }`: per-multi socket hash storage.
- Declares lifecycle APIs: `Curl_multi_ev_init()` and `Curl_multi_ev_cleanup()`.
- Declares assessment APIs: `Curl_multi_ev_assess_xfer()`, `Curl_multi_ev_assess_xfer_bset()`, and `Curl_multi_ev_assess_conn()`.
- Declares operational hooks: `Curl_multi_ev_assign()`, `Curl_multi_ev_dirty_xfers()`, `Curl_multi_ev_socket_done()`, `Curl_multi_ev_xfer_done()`, and `Curl_multi_ev_conn_done()`.

## Control Flow
- No executable control flow exists in the header.
- The declared functions are called by `multi.c` when transfers advance, sockets close, or application socket assignments change.

## Dependencies
- Includes `hash.h` because `struct curl_multi_ev` stores a `Curl_hash`.
- Forward declares `Curl_easy`, `Curl_multi`, `easy_pollset`, and `uint32_bset`.
- Depends on `curl_socket_t` and `CURLMcode` being available from surrounding curl headers.

## Integration Points
- `multihandle.h` embeds `struct curl_multi_ev` inside `struct Curl_multi`.
- `multi.c` consumes this header as the main internal contract for socket callback bookkeeping.
- Connection- and transfer-level metadata users rely on the exported `CURL_META_MEV_POLLSET` key matching the implementation in `multi_ev.c`.

## Risks
- This header defines a metadata key string shared across modules; changing it would silently break pollset caching and cleanup.
- The API surface assumes callers understand whether they are assessing a transfer or a connection and pass the correct object lifetimes.

## Test/Build Signals
- No tests or unit annotations are present in the header.
- The build signal is structural: if `struct Curl_multi` includes `curl_multi_ev`, these declarations must stay synchronized with `multi_ev.c`.
