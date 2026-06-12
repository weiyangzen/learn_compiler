# Research: sources/ccache/cmake/StdAtomic.cmake

## Purpose
This module determines whether the current toolchain needs `-latomic` for `std::atomic<long long>` support and wires the correct link dependency into `standard_settings`.

## Important APIs/Data Structures
- Cache variable: `LIBATOMIC_STATIC_PATH`.
- Probe variables: `std_atomic_without_libatomic`, `std_atomic_with_libatomic`.
- Consumer target: `standard_settings`.

## Control Flow
It compiles a small `std::atomic` test without extra libraries, retries with `atomic` if needed, fatally errors if both fail, and otherwise links either a discovered static `libatomic.a` or the generic `atomic` library depending on `STATIC_LINK`.

## Dependencies
It depends on `CheckCXXSourceCompiles`, `STATIC_LINK`, and the existence of a `standard_settings` target before inclusion.

## Integration Points
- Included from `StandardSettings.cmake`.
- Ensures the project’s platform abstraction around atomics is resolved centrally instead of per-target.

## Risks
The static `libatomic.a` search uses `NO_DEFAULT_PATH` with a narrow path list plus `LIBATOMIC_STATIC_PATH`, so unusual toolchain installs may need manual override. Failure is surfaced during configure, which is good but can surprise users.

## Test/Build Signals
The compile probes and resulting `STATUS` or `WARNING` messages are the direct signals. Successful final linking of targets using atomics is the downstream validation.
