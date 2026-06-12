# Research: sources/cmake/Tests/RunCMake/CMP0121/CMP0121-SUBLIST-length-NEW-stderr.txt

## Purpose
Golden stderr pattern for `CMP0121-SUBLIST-length-NEW` in the RunCMake policy suite. It captures the exact diagnostic family, warning mode, or generated-property trace the test expects.

## Important APIs/Data Structures
No executable APIs; the data structure is a regex-oriented golden transcript checked by RunCMake's output matcher. Visible command names inside the transcript include: include, list.
Policy markers visible in this file: CMP0121

## Control Flow
During test execution, the paired `.cmake` file triggers configure or build behavior, and the harness compares actual stderr against this stored pattern. Preview: `CMake Error at CMP0121-SUBLIST-length-Common\.cmake:3 \(list\): |   list index: invalid is not a valid index | Call Stack \(most recent call first\): |   CMP0121-SUBLIST-length-NEW\.cmake:2 \(include\)`.

## Dependencies
Depends on the sibling test driver with the same stem plus any common included CMake fragments that actually emit the diagnostics.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
Serves as the regression oracle for policy mode differences such as OLD deprecation warnings, WARN policy notices, NEW hard errors, or generated-file property traces.

## Risks
These files are brittle by design: line wording, path formatting, stack depth, and platform-specific noise can all invalidate the regex if CMake message formatting changes.

## Test/Build Signals
Signal shape: 8 lines and 253 characters. The preview shows expected stderr content `CMake Error at CMP0121-SUBLIST-length-Common\.cmake:3 \(list\): |   list index: invalid is not a valid index | Call Stack \(most recent call first\): |   CMP0121-SUBLIST-length-NEW\.cmake:2 \(include\)`.
Listed source size: 253 bytes.
