# Research: sources/cmake/Tests/RunCMake/CMP0156/CMP0156-WARN-stderr.txt

## Purpose
Golden stderr pattern for `CMP0156-WARN` in the RunCMake policy suite. It captures the exact diagnostic family, warning mode, or generated-property trace the test expects.

## Important APIs/Data Structures
No executable APIs; the data structure is a regex-oriented golden transcript checked by RunCMake's output matcher. Visible command names inside the transcript include: add_executable, add_library, include, policy.
Policy markers visible in this file: CMP0156

## Control Flow
During test execution, the paired `.cmake` file triggers configure or build behavior, and the harness compares actual stderr against this stored pattern. Preview: `CMake Warning \(policy\) at CMP0156-Common\.cmake:[0-9]+ \(add_library\): |   Policy CMP0156 is not set: De-duplicate libraries on link lines based on |   linker capabilities\.  Run "cmake --help-policy CMP0156" for policy details\. |   Use`.

## Dependencies
Depends on the sibling test driver with the same stem plus any common included CMake fragments that actually emit the diagnostics.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
Serves as the regression oracle for policy mode differences such as OLD deprecation warnings, WARN policy notices, NEW hard errors, or generated-file property traces.

## Risks
These files are brittle by design: line wording, path formatting, stack depth, and platform-specific noise can all invalidate the regex if CMake message formatting changes.

## Test/Build Signals
Signal shape: 38 lines and 1823 characters. The preview shows expected stderr content `CMake Warning \(policy\) at CMP0156-Common\.cmake:[0-9]+ \(add_library\): |   Policy CMP0156 is not set: De-duplicate libraries on link lines based on |   linker capabilities\.  Run "cmake --help-policy CMP0156" for policy details\. |   Use`.
Listed source size: 1823 bytes.
