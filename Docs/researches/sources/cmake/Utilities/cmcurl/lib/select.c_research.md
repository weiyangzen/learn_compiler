# Research: sources/cmake/Utilities/cmcurl/lib/select.c

## Purpose
This file centralizes socket readiness waiting for cmcurl. It wraps `poll()` and `select()` differences, normalizes timeout and error handling, and provides dynamic pollset containers used by higher-level connection state machines.

## Important APIs/data structures
- `Curl_socket_check()`: checks up to two read sockets plus one write socket and returns `CURL_CSELECT_*` bits.
- `Curl_poll()`: generic wrapper over `poll()` or `select()`.
- `struct easy_pollset`: dynamic socket/action set managed by `Curl_pollset_*`.
- `struct curl_pollfds` and `struct Curl_waitfds`: helper aggregators that fold sockets from pollsets into `pollfd` or public `curl_waitfd` arrays.
- Internal fallback `our_select()` for non-`poll()` builds, with Winsock-specific zero-fd handling.

## Control flow
The file first decides at compile time whether native `poll()` is available. `Curl_socket_check()` builds up to three `pollfd` entries, delegates to `Curl_poll()`, then translates `revents` back into curl-specific readiness bits. `Curl_poll()` short-circuits to `curlx_wait_ms()` when no valid sockets exist, otherwise it either calls `poll()` directly or builds `fd_set`s for `select()`. Both paths treat `EINTR` as a non-fatal timeout-style result. The second half of the file manages dynamic pollset arrays: initialize/reset, grow capacity, add/remove/fold sockets, convert pollsets to `pollfd`/`waitfd` arrays, and poll an entire `easy_pollset`.

## Dependencies
- `curl_setup.h` platform feature macros
- `urldata.h`, `connect.h`
- `select.h` for shared structs/macros
- `curlx/timediff.h`, `curlx/wait.h`
- Memory helpers such as `curlx_calloc`, `curlx_free`

## Integration points
- Protocol handlers such as SMB can expose socket interests through `Curl_pollset_add_inout()`.
- Higher layers can use `Curl_socket_check()` for small fixed readiness checks and `Curl_pollset_poll()` for per-easy dynamic sets.
- `Curl_waitfds_add_ps()` bridges internal pollsets to public wait APIs.

## Risks
- The `select()` fallback inherits `FD_SETSIZE` limits and rejects oversized descriptors.
- Pollset growth allocates and copies arrays, so allocation failures surface as transfer errors.
- Readiness semantics differ slightly across `poll()` and `select()`; this file attempts to normalize them but edge cases remain platform-sensitive.
- Winsock requires extra guarding against empty `fd_set`s.

## Test/build signals
- Hard build requirement: either `HAVE_SELECT` or `HAVE_POLL` must be defined.
- Feature probes drive materially different code paths: `HAVE_POLL`, `USE_WINSOCK`, `DEBUGBUILD`.
- Good runtime signals include correct `EINTR` handling, empty-socket timeout behavior, and pollset growth under load.
