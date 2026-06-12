# Research: sources/cmake/Utilities/cmcurl/lib/socketpair.h

## Purpose
Declares curl's internal wakeup-channel API used to build or emulate socketpair-like signaling for event-loop wakeups.

## Important APIs/Data Structures
- `Curl_wakeup_init(curl_socket_t socks[2], bool nonblocking)`
- `Curl_wakeup_destroy(curl_socket_t socks[2])`
- `Curl_wakeup_signal(curl_socket_t socks[2])`
- `Curl_wakeup_consume(curl_socket_t socks[2], bool all)`
- When socketpair support is disabled, `Curl_wakeup_destroy` is replaced with a no-op macro.

## Control Flow
- No runtime logic lives here.
- The header establishes the lifecycle contract: initialize, signal, consume, destroy.

## Dependencies
- Depends on `curl_setup.h` for `curl_socket_t`, `CURLcode`, and boolean types.
- Behavior is conditioned by `CURL_DISABLE_SOCKETPAIR`.

## Integration Points
- Used by multi/event code that needs a portable wakeup handle pair.
- Backed by `socketpair.c`, which implements the backend selection and error semantics.

## Risks
- Callers must understand that success and failure conventions differ across functions: init returns `<0`, signal returns `errno`-style status, and consume returns `CURLcode`.
- The no-op destroy macro in disabled builds means lifecycle expectations differ between configurations.

## Test/Build Signals
- The visible API changes under `CURL_DISABLE_SOCKETPAIR`.
- No tests or inline assertions are present in the header itself.
