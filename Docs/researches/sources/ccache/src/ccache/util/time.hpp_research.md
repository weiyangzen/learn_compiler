# Research: sources/ccache/src/ccache/util/time.hpp
## Purpose
This header centralizes ccache’s timestamp type and common conversions between chrono durations, `timespec`, and integer seconds/nanoseconds.

## Important APIs/Data Structures
The key type is `TimePoint`, defined as a `system_clock` time point with nanosecond precision. APIs include thread-safe `gmtime`/`localtime`, `now`, `sec`, `nsec_tot`, `nsec_part`, `timepoint_from_sec_nsec`, `timepoint_from_timespec`, and `to_timespec`.

## Control Flow
Most helpers are inline arithmetic conversions. The thread-safe time-structure conversion implementations live in `time.cpp`.

## Dependencies
It depends on `<chrono>`, `<ctime>`, and `<optional>`.

## Integration Points
This module is used by logging prefix generation, lock stale-time checks, timestamp updates, and any human-readable time formatting in `string.cpp`.

## Risks
The integer conversion helpers assume nanosecond arithmetic fits expected ranges and that callers handle epoch-based values correctly. `TimePoint` precision is explicit and may not match all underlying platform clock resolutions.

## Test/Build Signals
The inline conversions should be easy to cover. Platform-specific thread-safe `gmtime`/`localtime` behavior is the main implementation-sensitive aspect.
