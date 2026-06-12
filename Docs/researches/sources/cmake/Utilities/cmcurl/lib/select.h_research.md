# Research: sources/cmake/Utilities/cmcurl/lib/select.h

## Purpose
This header defines cmcurl’s internal readiness-waiting contract. It abstracts platform `pollfd` availability, exposes socket validation helpers, and declares the pollset/pollfd/waitfd utility APIs implemented in `select.c`.

## Important APIs/data structures
- Fallback `struct pollfd` plus `POLL*` constants for platforms lacking native poll headers.
- `Curl_socket_check()` and `Curl_poll()`.
- Socket validation macros: `VALID_SOCK`, `FDSET_SOCK`, `VERIFY_SOCK`.
- `struct easy_pollset`: dynamic array of sockets plus action bits (`CURL_POLL_IN`, `CURL_POLL_OUT`).
- `struct curl_pollfds` and `struct Curl_waitfds`: aggregation helpers.
- Pollset lifecycle and mutation APIs: `Curl_pollset_init`, `Curl_pollset_cleanup`, `Curl_pollset_change`, `Curl_pollset_set`, `Curl_pollset_poll`, `Curl_pollset_check`, `Curl_pollset_want_recv`, `Curl_pollset_want_send`.

## Control flow
This file is mostly declarative. Preprocessor branches first supply missing poll definitions, then specialize socket validation for Winsock versus POSIX. The rest defines the data structures and function signatures that higher layers use to construct readiness sets and translate them into `pollfd` or `curl_waitfd` views.

## Dependencies
- `curl_setup.h`
- System poll headers if present
- curl types such as `curl_socket_t`, `timediff_t`, `CURLcode`, `struct Curl_easy`, and `struct curl_waitfd`

## Integration points
- Any protocol handler needing event-driven IO can keep an `easy_pollset`.
- `select.c` provides the implementation.
- SMB in this subset uses `Curl_pollset_add_inout()` indirectly through its protocol poll callbacks.

## Risks
- Macros hide platform divergence, so misuse of raw sockets or invalid descriptors can fail differently across builds.
- `easy_pollset` uses parallel arrays, which are efficient but require careful synchronization between `sockets[]`, `actions[]`, `n`, and `count`.
- The internal-only `CURL_CSELECT_IN2` bit must remain consistent with public select bit definitions.

## Test/build signals
- Build behavior depends on `HAVE_POLL_H`, `HAVE_SYS_POLL_H`, and `USE_WINSOCK`.
- Debug builds add pollset initialization magic, which is a signal that assertions should catch lifecycle misuse.
- Successful integration requires the header to compile cleanly on both native-poll and fallback-poll platforms.
