# Research: sources/cmake/Tests/CMakeLib/testAffinity.cxx

## Purpose
Small probe executable that reports whether CPU affinity information is available through `cmAffinity`.

## Important APIs/Data Structures
- `cmAffinity::GetProcessorsAvailable()`.
- `std::set<size_t>` representing available processor IDs.

## Control Flow
- Queries available processors.
- Prints either the affinity mask count or that the platform does not support the feature.
- Always returns `0`.

## Dependencies
- Includes `cmAffinity.h` and standard IO/container headers.

## Integration Points
- Built as a standalone executable from `Tests/CMakeLib/CMakeLists.txt`.
- Useful as a smoke signal for affinity support without embedding strict platform assumptions into the test suite.

## Risks
- Does not assert anything; it is observational rather than pass/fail validating.
- Platform differences are expected, so automation must not over-interpret the printed message.

## Test/Build Signals
- Presence in the build tree indicates affinity support code compiles.
- Runtime output is informational instead of assertion-driven.
