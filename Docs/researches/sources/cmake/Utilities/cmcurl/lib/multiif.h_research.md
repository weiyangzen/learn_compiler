# Research: sources/cmake/Utilities/cmcurl/lib/multiif.h

## Purpose
Declares the internal service interface exported by `multi.c` to the rest of curl: timer management, connection attachment, dirty-transfer scheduling, pollset extraction, buffer borrowing, and multi-handle construction helpers.

## Important APIs/Data Structures
- Timer APIs: `Curl_expire()`, `Curl_expire_ex()`, `Curl_expire_clear()`, and `Curl_expire_done()`.
- Connection/multiplex helpers: `Curl_attach_connection()`, `Curl_detach_connection()`, `Curl_multiplex_wanted()`, `Curl_is_connecting()`, and `Curl_multi_connchanged()`.
- Scheduler APIs: `Curl_multi_handle()`, `Curl_multi_add_perform()`, `Curl_multi_pollset()`, `Curl_multi_get_easy()`, `Curl_multi_mark_dirty()`, `Curl_multi_clear_dirty()`, and `Curl_multi_set_now()`.
- Shared buffer APIs: `Curl_multi_xfer_buf_borrow/release()`, `Curl_multi_xfer_ulbuf_borrow/release()`, and `Curl_multi_xfer_sockbuf_borrow/release()`.
- Callback guard helpers: `Curl_set_in_callback()` and `Curl_is_in_callback()`.

## Control Flow
- The header contains no executable flow.
- It exposes the stable internal entry points other modules use to drive the multi scheduler without reaching into `multi.c` internals directly.

## Dependencies
- Relies on `struct Curl_multi`, `struct Curl_easy`, `struct connectdata`, `struct easy_pollset`, and curl timer/timeout types being defined elsewhere.
- The signatures show direct coupling to the transfer state machine, timer system, and shared-buffer policy implemented in `multi.c`.

## Integration Points
- `multi_ev.c` uses `Curl_multi_pollset()`, `Curl_multi_mark_dirty()`, and `Curl_multi_get_easy()`.
- Protocol and connection code can schedule timers and manage connection ownership through the declarations here.
- The shared buffer APIs are consumed by transfer and I/O code that wants multi-level buffer reuse.

## Risks
- This header is effectively the internal ABI for `multi.c`; signature drift would break multiple subsystems at once.
- Borrow/release APIs document strict single-borrow semantics. Callers that ignore those contracts can trigger `CURLE_AGAIN` or invalid pointer reuse.
- `Curl_multi_handle()` exposes sizing knobs that directly affect internal hash/table capacities; misuse could change scheduler behavior or memory pressure.

## Test/Build Signals
- The comments document expected return codes and usage constraints, which act as the main behavioral contract for consumers.
- No tests or unit annotations are present in the header itself.
- Build correctness depends on these declarations matching `multi.c` exactly.
