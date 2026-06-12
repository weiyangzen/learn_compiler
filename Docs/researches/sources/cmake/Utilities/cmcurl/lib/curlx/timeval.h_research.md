# Research: sources/cmake/Utilities/cmcurl/lib/curlx/timeval.h

## Purpose
- Declares libcurl's portable time representation and timing helper APIs.

## Important APIs/Data Structures
- Defines `struct curltime` with `tv_sec` and `tv_usec`.
- Declares `curlx_now_init` on Windows, `curlx_now`, `curlx_pnow`, `curlx_timediff_ms`, `curlx_ptimediff_ms`, `curlx_timediff_ceil_ms`, `curlx_timediff_us`, `curlx_ptimediff_us`, and `curlx_gmtime`.

## Control Flow
- No runtime implementation is present here.
- The interface makes a distinction between by-value and by-pointer time-difference helpers and between millisecond and microsecond resolution.

## Dependencies
- Includes `curl_setup.h` and `curlx/timediff.h`.

## Integration Points
- Shared time API for timeout logic, scheduling, and UTC time conversion across the library.
- Serves as the type boundary between portable libcurl timing logic and platform-specific implementations in `timeval.c`.

## Risks
- Callers must know whether their use case requires monotonic-ish deltas or wall-clock semantics; the header does not enforce that distinction.
- Windows initialization requirements are easy to miss outside the main library initialization path.

## Test/Build Signals
- Implementation tests and multi-platform builds provide the real signal; the header mainly defines the contract.

