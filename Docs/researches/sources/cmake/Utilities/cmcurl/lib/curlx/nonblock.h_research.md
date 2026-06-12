# Research: sources/cmake/Utilities/cmcurl/lib/curlx/nonblock.h

## Purpose
- Declares the internal socket nonblocking helper.

## Important APIs/Data Structures
- Declares `int curlx_nonblock(curl_socket_t sockfd, int nonblock);`.

## Control Flow
- No runtime logic is present in the header.
- Semantically, the second argument is a boolean-style selector for blocking vs non-blocking mode.

## Dependencies
- Depends on `curl_setup.h` for `curl_socket_t`.

## Integration Points
- Used by socket-management code that wants a platform-neutral toggle routine.

## Risks
- Very small surface area; main risk is callers assuming more specific error semantics than the platform-dependent implementation guarantees.

## Test/Build Signals
- Implementation coverage on each supported backend is what matters; the header itself provides no extra signals.

