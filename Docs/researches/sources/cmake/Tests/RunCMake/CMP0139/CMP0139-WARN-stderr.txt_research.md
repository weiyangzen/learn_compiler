# Research: sources/cmake/Tests/RunCMake/CMP0139/CMP0139-WARN-stderr.txt

## Purpose
Golden stderr pattern for `CMP0139-WARN` in the RunCMake policy suite. It captures the exact diagnostic family, warning mode, or generated-property trace the test expects.

## Important APIs/Data Structures
No executable APIs; the data structure is a regex-oriented golden transcript checked by RunCMake's output matcher. Visible command names inside the transcript include: if, include, policy.
Policy markers visible in this file: CMP0139

## Control Flow
During test execution, the paired `.cmake` file triggers configure or build behavior, and the harness compares actual stderr against this stored pattern. Preview: `CMake Warning \(policy\) at CMP0139-WARN\.cmake:[0-9]+ \(if\): |   Policy CMP0139 is not set: The if\(\) command supports path comparisons using |   PATH_EQUAL operator\.  Run "cmake --help-policy CMP0139" for policy details\. |   Use the c`.

## Dependencies
Depends on the sibling test driver with the same stem plus any common included CMake fragments that actually emit the diagnostics.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
Serves as the regression oracle for policy mode differences such as OLD deprecation warnings, WARN policy notices, NEW hard errors, or generated-file property traces.

## Risks
These files are brittle by design: line wording, path formatting, stack depth, and platform-specific noise can all invalidate the regex if CMake message formatting changes.

## Test/Build Signals
Signal shape: 20 lines and 826 characters. The preview shows expected stderr content `CMake Warning \(policy\) at CMP0139-WARN\.cmake:[0-9]+ \(if\): |   Policy CMP0139 is not set: The if\(\) command supports path comparisons using |   PATH_EQUAL operator\.  Run "cmake --help-policy CMP0139" for policy details\. |   Use the c`.
Listed source size: 826 bytes.
