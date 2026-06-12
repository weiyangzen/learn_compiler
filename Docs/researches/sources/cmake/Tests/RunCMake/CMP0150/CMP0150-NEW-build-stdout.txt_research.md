# Research: sources/cmake/Tests/RunCMake/CMP0150/CMP0150-NEW-build-stdout.txt

## Purpose
Golden stdout pattern for `CMP0150-NEW-build` in the RunCMake policy suite. It captures the exact diagnostic family, warning mode, or generated-property trace the test expects.

## Important APIs/Data Structures
No executable APIs; the data structure is a regex-oriented golden transcript checked by RunCMake's output matcher. It references diagnostics rather than callable commands.
Policy markers visible in this file: None declared in this file.

## Control Flow
During test execution, the paired `.cmake` file triggers configure or build behavior, and the harness compares actual stdout against this stored pattern. Preview: `.*-- Configured bottom project | .*ExternalProject for ep-Y | .*-- Configured bottom project | [^\n]*-- Completed configuring project middle`.

## Dependencies
Depends on the sibling test driver with the same stem plus any common included CMake fragments that actually emit the diagnostics.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
Serves as the regression oracle for policy mode differences such as OLD deprecation warnings, WARN policy notices, NEW hard errors, or generated-file property traces.

## Risks
These files are brittle by design: line wording, path formatting, stack depth, and platform-specific noise can all invalidate the regex if CMake message formatting changes.

## Test/Build Signals
Signal shape: 7 lines and 214 characters. The preview shows expected stdout content `.*-- Configured bottom project | .*ExternalProject for ep-Y | .*-- Configured bottom project | [^\n]*-- Completed configuring project middle`.
Listed source size: 214 bytes.
