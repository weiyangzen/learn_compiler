# Research: sources/cmake/Utilities/cmcurl/lib/curlx/timediff.h

## Purpose
- Declares the internal timeout-difference type and the helpers that convert between milliseconds and `struct timeval`.

## Important APIs/Data Structures
- Defines `timediff_t` as `curl_off_t`, plus `FMT_TIMEDIFF_T`, `TIMEDIFF_T_MAX`, and `TIMEDIFF_T_MIN`.
- Declares `curlx_mstotv` and `curlx_tvtoms`.

## Control Flow
- No runtime logic is present in the header.
- The key contract is that libcurl uses a wide integer type for time deltas even on 32-bit `time_t` systems.

## Dependencies
- Includes `curl_setup.h`.

## Integration Points
- Shared by wait/timer code and by `curlx/timeval.h`.

## Risks
- Callers may incorrectly assume `timediff_t` maps directly to native timeout types; conversion helpers are required for portability.

## Test/Build Signals
- The broad type definition is validated mainly through large-timeout regression tests and cross-platform builds.

