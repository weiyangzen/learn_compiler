# Research: sources/cmake/Tests/RunCMake/CMP0118/CMP0118-OLD-Test4b-stderr.txt

## Purpose
Golden stderr pattern for `CMP0118-OLD-Test4b` in the RunCMake policy suite. It captures the exact diagnostic family, warning mode, or generated-property trace the test expects.

## Important APIs/Data Structures
No executable APIs; the data structure is a regex-oriented golden transcript checked by RunCMake's output matcher. Visible command names inside the transcript include: cmake_policy, deprecated, include, target_sources.
Policy markers visible in this file: CMP0118

## Control Flow
During test execution, the paired `.cmake` file triggers configure or build behavior, and the harness compares actual stderr against this stored pattern. Preview: `^CMake Warning \(deprecated\) at CMP0118-OLD-Test4b\.cmake:[0-9]+ \(cmake_policy\): |   The OLD behavior for policy CMP0118 will be removed from a future version |   of CMake\. |   The cmake-policies\(7\) manual explains that the OLD behavi`.

## Dependencies
Depends on the sibling test driver with the same stem plus any common included CMake fragments that actually emit the diagnostics.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
Serves as the regression oracle for policy mode differences such as OLD deprecation warnings, WARN policy notices, NEW hard errors, or generated-file property traces.

## Risks
These files are brittle by design: line wording, path formatting, stack depth, and platform-specific noise can all invalidate the regex if CMake message formatting changes.

## Test/Build Signals
Signal shape: 108 lines and 5943 characters. The preview shows expected stderr content `^CMake Warning \(deprecated\) at CMP0118-OLD-Test4b\.cmake:[0-9]+ \(cmake_policy\): |   The OLD behavior for policy CMP0118 will be removed from a future version |   of CMake\. |   The cmake-policies\(7\) manual explains that the OLD behavi`.
Listed source size: 5943 bytes.
