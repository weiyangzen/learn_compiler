# Research: sources/cmake/Tests/RunCMake/CMP0126/CMP0126-WARN-stderr.txt

## Purpose
Golden stderr pattern for `CMP0126-WARN` in the RunCMake policy suite. It captures the exact diagnostic family, warning mode, or generated-property trace the test expects.

## Important APIs/Data Structures
No executable APIs; the data structure is a regex-oriented golden transcript checked by RunCMake's output matcher. Visible command names inside the transcript include: CACHE, include, policy, set.
Policy markers visible in this file: CMP0126

## Control Flow
During test execution, the paired `.cmake` file triggers configure or build behavior, and the harness compares actual stderr against this stored pattern. Preview: `CMake Warning \(policy\) at CMP0126-WARN\.cmake:[0-9]+ \(set\): |   Policy CMP0126 is not set: set\(CACHE\) does not remove a normal variable of |   the same name\.  Run "cmake --help-policy CMP0126" for policy details\.  Use |   the cmake_`.

## Dependencies
Depends on the sibling test driver with the same stem plus any common included CMake fragments that actually emit the diagnostics.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
Serves as the regression oracle for policy mode differences such as OLD deprecation warnings, WARN policy notices, NEW hard errors, or generated-file property traces.

## Risks
These files are brittle by design: line wording, path formatting, stack depth, and platform-specific noise can all invalidate the regex if CMake message formatting changes.

## Test/Build Signals
Signal shape: 11 lines and 580 characters. The preview shows expected stderr content `CMake Warning \(policy\) at CMP0126-WARN\.cmake:[0-9]+ \(set\): |   Policy CMP0126 is not set: set\(CACHE\) does not remove a normal variable of |   the same name\.  Run "cmake --help-policy CMP0126" for policy details\.  Use |   the cmake_`.
Listed source size: 580 bytes.
