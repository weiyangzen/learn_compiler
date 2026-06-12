# Research: sources/cmake/Modules/TestForSSTREAM.cmake

## Purpose
Checks whether `<sstream>` exists and basic `std::ostringstream` behavior works, then exposes both positive and negative cache-style results.

## Important APIs/Data Structures
- `try_compile(CMAKE_HAS_ANSI_STRING_STREAM SOURCES ${CMAKE_ROOT}/Modules/TestForSSTREAM.cxx)`.
- Internal cache variable `CMAKE_NO_ANSI_STRING_STREAM`.
- Positive result variable `CMAKE_HAS_ANSI_STRING_STREAM`.

## Control Flow
- If `CMAKE_HAS_ANSI_STRING_STREAM` is undefined, the module compiles the probe source.
- Success emits `found` and sets `CMAKE_NO_ANSI_STRING_STREAM=0`; failure emits `not found` and sets it to `1`.

## Dependencies
- Depends on `${CMAKE_ROOT}/Modules/TestForSSTREAM.cxx`.
- Requires a functional C++ compiler and standard library.

## Integration Points
- Supports legacy compatibility code that conditionally includes `<sstream>`.
- Result variables are intended for configure-time headers and conditional compilation.

## Risks
- Positive and negative variables coexist and can be misread.
- This check is obsolete for modern toolchains but still incurs a compile probe.

## Test/Build Signals
- Emits `Check for sstream` and `found`/`not found`.
- Cache state persists the probe result across reconfigure runs.
