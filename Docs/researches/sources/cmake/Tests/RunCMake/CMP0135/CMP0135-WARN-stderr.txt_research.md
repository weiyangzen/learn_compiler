# Research: sources/cmake/Tests/RunCMake/CMP0135/CMP0135-WARN-stderr.txt

## Purpose
Golden stderr pattern for `CMP0135-WARN` in the RunCMake policy suite. It captures the exact diagnostic family, warning mode, or generated-property trace the test expects.

## Important APIs/Data Structures
No executable APIs; the data structure is a regex-oriented golden transcript checked by RunCMake's output matcher. Visible command names inside the transcript include: author, message.
Policy markers visible in this file: CMP0135

## Control Flow
During test execution, the paired `.cmake` file triggers configure or build behavior, and the harness compares actual stderr against this stored pattern. Preview: `CMake Warning \(author\) at .*/Modules/ExternalProject/shared_internal_commands\.cmake:[0-9]+ \(message\): |   The DOWNLOAD_EXTRACT_TIMESTAMP option was not given and policy CMP0135 is |   not set\.  The policy's OLD behavior will be used\.`.

## Dependencies
Depends on the sibling test driver with the same stem plus any common included CMake fragments that actually emit the diagnostics.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
Serves as the regression oracle for policy mode differences such as OLD deprecation warnings, WARN policy notices, NEW hard errors, or generated-file property traces.

## Risks
These files are brittle by design: line wording, path formatting, stack depth, and platform-specific noise can all invalidate the regex if CMake message formatting changes.

## Test/Build Signals
Signal shape: 21 lines and 1405 characters. The preview shows expected stderr content `CMake Warning \(author\) at .*/Modules/ExternalProject/shared_internal_commands\.cmake:[0-9]+ \(message\): |   The DOWNLOAD_EXTRACT_TIMESTAMP option was not given and policy CMP0135 is |   not set\.  The policy's OLD behavior will be used\.`.
Listed source size: 1405 bytes.
