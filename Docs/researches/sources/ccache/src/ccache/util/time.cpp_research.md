# Research: sources/ccache/src/ccache/util/time.cpp
## Purpose
`time.cpp` provides thread-safe wrappers around `gmtime` and `localtime`, abstracting over platforms that do or do not provide reentrant variants.

## Important APIs/Data Structures
The two exported functions are `gmtime(std::optional<TimePoint>)` and `localtime(std::optional<TimePoint>)`. On non-reentrant platforms they use a static `std::mutex`.

## Control Flow
Each function chooses either the supplied time or `now()`, converts it to `time_t` seconds, and then calls `gmtime_r`/`localtime_r` when available. Otherwise it serializes access to the legacy global-state C functions under a mutex and copies the resulting `tm`.

## Dependencies
It depends on `time.hpp` and `<mutex>`.

## Integration Points
`logging.cpp` and `string.cpp` use these wrappers to format timestamps without inheriting the thread-unsafety of plain `gmtime`/`localtime`.

## Risks
Precision is truncated to whole seconds before conversion to `tm`, which is expected but worth noting. The fallback mutex serializes calls process-wide on platforms lacking reentrant APIs.

## Test/Build Signals
Feature macros `HAVE_GMTIME_R` and `HAVE_LOCALTIME_R` control which path builds. Concurrent logging/timestamp formatting is the natural runtime stress case.
