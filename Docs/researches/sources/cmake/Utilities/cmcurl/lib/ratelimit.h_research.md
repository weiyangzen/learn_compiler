# Research: sources/cmake/Utilities/cmcurl/lib/ratelimit.h

## Purpose
`ratelimit.h` declares libcurl's internal token-bucket rate limiter and documents its semantics in unusually concrete terms, including burst behavior, blocking, and the special meaning of a zero rate.

## Important APIs/Data Structures
- `struct Curl_rlimit` stores the configured rate, burst, per-step derived values, current token count, elapsed spare time, timestamp, and blocked bit.
- The API surface includes initialization/start, token availability/drain, wait-time prediction, next-step prediction, and block state toggling.

## Control Flow
- The header establishes the intended lifecycle:
  initialize from configured rates, start for a transfer, query available tokens before I/O, drain after bytes move, and optionally block/unblock during pauses or hold states.

## Dependencies
- Depends on `curlx/timeval.h` and `struct Curl_easy`-adjacent time types.

## Integration Points
- Progress, request, and transfer code use this interface for send and receive throttling.
- The detailed comments serve as part of the contract for callers and maintainers, especially around burst versus average-rate semantics.

## Risks
- Callers must understand that negative tokens are possible after drain and are meaningful for wait estimation.
- The documented semantics around blocking and zero-rate behavior are easy to violate if future changes bypass this API.

## Test/Build Signals
- The rich comments are effectively specification-level documentation.
- Compile coverage is broad because the limiter is embedded in progress state.
