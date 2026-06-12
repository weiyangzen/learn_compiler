# Research: sources/cmake/Modules/TestForANSIStreamHeaders.cmake

## Purpose
Detects whether standard C++ stream headers such as `<iostream>` are available without the legacy `.h` suffix and records the answer in `CMAKE_NO_ANSI_STREAM_HEADERS`.

## Important APIs/Data Structures
- Includes `CheckIncludeFileCXX.cmake`.
- Uses `check_include_file_cxx(iostream CMAKE_ANSI_STREAM_HEADERS)`.
- Internal cache variable `CMAKE_NO_ANSI_STREAM_HEADERS`.

## Control Flow
- If `CMAKE_NO_ANSI_STREAM_HEADERS` is unset/falsey, it checks whether `iostream` can be included.
- Success maps to `CMAKE_NO_ANSI_STREAM_HEADERS=0`; failure maps to `1`.
- The result is marked advanced so it stays out of normal cache views.

## Dependencies
- Relies on the `CheckIncludeFileCXX` helper module and an available C++ compiler.

## Integration Points
- Supports older portability code that conditionally selects `<iostream>` vs `<iostream.h>`.
- Typically feeds generated config headers.

## Risks
- The guard uses `if(NOT CMAKE_NO_ANSI_STREAM_HEADERS)` rather than `if(NOT DEFINED ...)`, so a cached `0` causes the body to rerun while `1` suppresses it.
- The meaning of the variable is inverted from the positive probe name.

## Test/Build Signals
- Successful include checks populate `CMAKE_ANSI_STREAM_HEADERS`.
- The long-lived signal is the internal cache entry `CMAKE_NO_ANSI_STREAM_HEADERS`.
