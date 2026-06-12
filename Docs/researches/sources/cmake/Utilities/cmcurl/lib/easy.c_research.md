# Research: sources/cmake/Utilities/cmcurl/lib/easy.c

## Purpose
Implements the core easy-handle API surface and associated global initialization: `curl_global_*`, `curl_easy_*`, the blocking `easy_perform` wrapper built on the multi interface, connect-only send/receive helpers, handle duplication/reset, pause management, and easy-handle metadata storage.

## Important APIs/data structures
- Global lifecycle: `curl_global_init`, `curl_global_init_mem`, `curl_global_cleanup`, `curl_global_trace`, `curl_global_sslset`.
- Easy lifecycle: `curl_easy_init`, `curl_easy_cleanup`, `curl_easy_getinfo`, `curl_easy_duphandle`, `curl_easy_reset`.
- Transfer execution: `curl_easy_perform`, debug-only `curl_easy_perform_ev`, internal `easy_perform`, `easy_transfer`, `easy_events`.
- Pause and connect-only I/O: `curl_easy_pause`, `curl_easy_recv`, `curl_easy_send`, `Curl_connect_only_attach`, `Curl_senddata`, `curl_easy_upkeep`.
- SSL session transport: `curl_easy_ssls_import`, `curl_easy_ssls_export`.
- Metadata map helpers: `Curl_meta_set`, `Curl_meta_remove`, `Curl_meta_get`, `Curl_meta_reset`.
- Internal debug event structs: `socketmonitor`, `events`.

## Control flow
- `global_init()` is reference-counted through `initialized`; the first caller initializes tracing, SSL, QUIC, Win32, Amiga, macOS, async resolver, and SSH subsystems, then records `easy_init_flags`.
- Thread safety around global init/cleanup is provided through macros from [`easy_lock.h`](sources/cmake/Utilities/cmcurl/lib/easy_lock.h) when supported.
- `curl_easy_init()` lazily triggers `global_init()` if needed, then allocates a handle through `Curl_open()`.
- `easy_perform()` rejects handles already in a multi, detaches stale connect-only connections, lazily creates or reuses a single-handle multi, copies a few relevant easy options to it, adds the handle, installs SIGPIPE handling, runs either `easy_transfer()` or debug event loop `easy_events()`, and removes the handle afterward while preserving the multi for reuse.
- `curl_easy_pause()` computes old/new send and receive pause state, forwards changes to the transfer and reader layers, marks the multi dirty, updates timers and event assessments, and preserves callback-recursion state if called from inside a callback.
- `curl_easy_duphandle()` deep-copies user settings, strings, blobs, MIME posts, cookies, URL/referer buffers, SSL engine selection, alt-svc and HSTS state, but intentionally starts with fresh runtime state and metadata.
- Metadata helpers store arbitrary per-handle objects in `data->meta_hash` with destructor callbacks.

## Dependencies
- Broad integration with the rest of libcurl: transfer, URL, multi, connection, send/recv, progress, SSL, SSH, QUIC, MIME, select/poll, buffers, HSTS, alt-svc, and tracing.
- `easy_lock.h` for thread-safe global init.
- `easyif.h` declares a subset of private APIs exported from this file.

## Integration points
- This is the main bridge between public libcurl API entry points and internal multi/connection machinery.
- `easy_perform()` reuses a hidden multi handle to preserve connection pools and caches across repeated blocking transfers on the same easy handle.
- Metadata storage is consumed by protocol-specific modules in this subset, for example [`file.c`](sources/cmake/Utilities/cmcurl/lib/file.c) and [`doh.c`](sources/cmake/Utilities/cmcurl/lib/doh.c).

## Risks
- Global init/cleanup ordering is delicate because it coordinates many subsystems and uses manual reference counting.
- `easy_events()` exists only in debug builds and uses a static `events` struct, so its semantics differ from production `curl_easy_perform()`.
- Connect-only helpers depend on detached/reattached connection state; misuse after the connection is gone returns generic unsupported errors.
- Handle duplication intentionally copies configuration, not live transfer state; callers expecting a true clone of in-flight conditions will be surprised.

## Test/build signals
- Many API-level behaviors here are natural integration-test targets: repeated global init/cleanup, blocking transfers, pause/unpause, connect-only I/O, duplication, and reset.
- Several code paths are build-specific: `DEBUGBUILD`, SSL session export support, websockets, platform init hooks, and thread-safe lock availability.
- The file includes extensive guardrails for recursive API calls and bad handle detection, which should be exercised in negative tests.
