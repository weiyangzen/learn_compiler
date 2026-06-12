# Research: sources/cmake/Utilities/cmcurl/lib/curlx/wait.h

## Purpose
Declares the portable millisecond wait helper used by libcurl internals.

## Important APIs/data structures
- `int curlx_wait_ms(timediff_t timeout_ms);`

## Control flow
- No runtime logic in the header.

## Dependencies
- `curl_setup.h` for `timediff_t` and portability definitions.
- Implementation in [`wait.c`](sources/cmake/Utilities/cmcurl/lib/curlx/wait.c).

## Integration points
- Included by components that need a sleep/delay primitive without direct platform branching, including [`easy.c`](sources/cmake/Utilities/cmcurl/lib/easy.c).

## Risks
- Minimal header; the main risk is callers assuming semantics other than the implementation’s finite-wait contract.

## Test/build signals
- Compiles wherever `curl_setup.h` provides `timediff_t`.
