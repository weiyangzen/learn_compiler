# Research: sources/cmake/Utilities/cmcurl/lib/asyn-base.c

## Purpose
This file provides resolver-backend-independent async DNS utilities shared by c-ares and threaded resolver implementations, including timeout accounting, c-ares polling helpers, and generic async cleanup/failure reporting.

## Important APIs/Data Structures
- `Curl_async_timeleft_ms` computes resolver-specific remaining time.
- Under `USE_ARES`, `Curl_ares_pollset`, `Curl_ares_timeout_ms`, and `Curl_ares_perform` provide common c-ares event-loop glue.
- Under `USE_CURL_ASYNC`, `Curl_async_shutdown`, `Curl_async_destroy`, and `Curl_async_failed` provide common lifecycle and error-reporting logic for `struct Curl_resolv_async`.

## Control Flow
Timeout handling first prefers `async->timeout_ms` relative to `async->start`, otherwise falling back to the transfer-wide timeout. The c-ares helpers translate c-ares socket bitmaps into curl pollset entries, merge curl and c-ares timeout constraints, and drive `ares_process_fd` after polling or on timeout. Generic async shutdown sets the `shutdown` bit, delegates backend-specific cleanup (`ares`, threaded, and optional DoH), and destroys the `Curl_resolv_async` object when requested. Failure reporting selects host-vs-proxy wording based on `async->for_proxy` and returns the matching curl error code.

## Dependencies
- Depends on c-ares when `USE_ARES` is enabled.
- Uses curl timing, polling, progress, and DoH cleanup helpers from surrounding internals.
- Requires `struct Curl_resolv_async` from `asyn.h`.

## Integration Points
- Shared directly by both resolver backends instead of duplicating timeout or error logic.
- `Curl_ares_pollset` and `Curl_ares_perform` are called from both `asyn-ares.c` and the threaded backend's optional HTTPS RR path.
- `Curl_async_failed` standardizes user-visible resolution failure messages.

## Risks
- `Curl_ares_perform` always calls `ares_process_fd` on timeout; removing that would break c-ares timeout progression.
- Generic destroy assumes backend-specific cleanup functions are idempotent once `shutdown` is set.
- Error code selection for proxy vs host resolution depends on `for_proxy` being set correctly by callers upstream.

## Test/Build Signals
- `#error` on old c-ares versions indicates these helpers are maintained against a minimum API baseline.
- The explicit distinction between shutdown and destroy is a signal that in-flight async resolution cancellation semantics matter and are tested indirectly by connection teardown paths.
