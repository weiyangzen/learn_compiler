# Research: sources/cmake/Tests/RunCMake/CMP0150/CMP0150-OLD-stderr.txt

## Purpose
Golden stderr pattern for `CMP0150-OLD` in the RunCMake policy suite. It captures the exact diagnostic family, warning mode, or generated-property trace the test expects.

## Important APIs/Data Structures
No executable APIs; the data structure is a regex-oriented golden transcript checked by RunCMake's output matcher. Visible command names inside the transcript include: cmake_policy, deprecated.
Policy markers visible in this file: CMP0150

## Control Flow
During test execution, the paired `.cmake` file triggers configure or build behavior, and the harness compares actual stderr against this stored pattern. Preview: `^CMake Warning \(deprecated\) at ([^ | ]*/Tests/RunCMake/CMP0150/)?OLD-build/Top/CMakeLists\.txt:[0-9]+ \(cmake_policy\): |   The OLD behavior for policy CMP0150 will be removed from a future version |   of CMake\.`.

## Dependencies
Depends on the sibling test driver with the same stem plus any common included CMake fragments that actually emit the diagnostics.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
Serves as the regression oracle for policy mode differences such as OLD deprecation warnings, WARN policy notices, NEW hard errors, or generated-file property traces.

## Risks
These files are brittle by design: line wording, path formatting, stack depth, and platform-specific noise can all invalidate the regex if CMake message formatting changes.

## Test/Build Signals
Signal shape: 11 lines and 582 characters. The preview shows expected stderr content `^CMake Warning \(deprecated\) at ([^ | ]*/Tests/RunCMake/CMP0150/)?OLD-build/Top/CMakeLists\.txt:[0-9]+ \(cmake_policy\): |   The OLD behavior for policy CMP0150 will be removed from a future version |   of CMake\.`.
Listed source size: 582 bytes.
