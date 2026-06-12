# Research: sources/ccache/src/ccache/util/timer.hpp
## Purpose
`Timer` is a minimal steady-clock stopwatch utility for measuring elapsed time in seconds or milliseconds.

## Important APIs/Data Structures
The class stores `std::chrono::steady_clock::time_point m_start` and exposes `measure_s`, `measure_ms`, and `reset`.

## Control Flow
Construction calls `reset()`. `measure_s()` computes the elapsed steady-clock duration and casts it to `double` seconds; `measure_ms()` scales that by 1000.

## Dependencies
It depends only on `<chrono>` and `<string>`.

## Integration Points
Any performance-sensitive code or diagnostics inside ccache can use this helper instead of re-implementing stopwatch logic.

## Risks
The API is intentionally tiny and does not expose pause/resume or explicit duration objects. It is suitable for local measurement, not for persisted timestamps.

## Test/Build Signals
This is header-only and easy to compile-check. Runtime tests would only need to validate monotonic elapsed measurement and reset behavior.
