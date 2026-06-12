# Research: sources/cmake/Utilities/cmcurl/lib/curlx/timeval.c

## Purpose
- Implements portable “current time”, time-difference, and UTC `gmtime` helpers for libcurl.

## Important APIs/Data Structures
- Public functions are `curlx_now_init` (Windows), `curlx_pnow`, `curlx_now`, `curlx_ptimediff_ms`, `curlx_timediff_ms`, `curlx_timediff_ceil_ms`, `curlx_ptimediff_us`, `curlx_timediff_us`, and `curlx_gmtime`.
- Uses `struct curltime { time_t tv_sec; int tv_usec; }`.
- Windows builds also expose the `LARGE_INTEGER Curl_freq` state for performance-counter scaling.

## Control Flow
- `curlx_pnow` is platform-selected at compile time: Windows performance counters, `clock_gettime` monotonic/monotonic_raw, `mach_absolute_time`, `gettimeofday`, or plain `time()`.
- Difference helpers subtract `older` from `newer` and saturate to `TIMEDIFF_T_MAX/MIN` on huge deltas.
- `curlx_gmtime` selects `gmtime_s`, `gmtime_r`, or plain `gmtime`, copying into caller storage and returning `CURLE_BAD_FUNCTION_ARGUMENT` on failure.

## Dependencies
- Depends on `curlx/timeval.h`, and on platform-specific headers such as `system_win32.h`, `<mach/mach_time.h>`, and MinGW time compatibility headers.

## Integration Points
- Central timing primitive for timeout logic, retry calculations, and logging of future/past deadlines.
- `curl_threads.c` explicitly avoids `curlx_now()` for POSIX timed waits because those waits need wall-clock absolute time, showing that callers must understand the monotonic-vs-wall-clock distinction.

## Risks
- Time source behavior differs significantly by platform; some branches are monotonic, others can jump with wall-clock adjustments.
- Windows requires `curlx_now_init()` in tool/test contexts before using the counter-based clock.
- Saturating arithmetic hides overflow by design; callers see clamped values instead of hard failures.

## Test/Build Signals
- Comments reference `@unittest: 1323` for millisecond time-diff behavior.
- Cross-platform timing builds are important because different source branches compile on Windows, Apple, POSIX monotonic, and fallback targets.

