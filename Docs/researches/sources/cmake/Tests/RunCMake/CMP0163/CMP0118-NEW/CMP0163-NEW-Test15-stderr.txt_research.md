# Research: sources/cmake/Tests/RunCMake/CMP0163/CMP0118-NEW/CMP0163-NEW-Test15-stderr.txt

## Purpose
Golden stderr pattern for `CMP0163-NEW-Test15` in the RunCMake policy suite. It captures the exact diagnostic family, warning mode, or generated-property trace the test expects.

## Important APIs/Data Structures
No executable APIs; the data structure is a regex-oriented golden transcript checked by RunCMake's output matcher. Visible command names inside the transcript include: add_subdirectory, author, include, set_property.
Policy markers visible in this file: CMP0118, CMP0163

## Control Flow
During test execution, the paired `.cmake` file triggers configure or build behavior, and the harness compares actual stderr against this stored pattern. Preview: `^(CMake Warning \(author\) at subdir-Common-Test15/CMakeLists\.txt:[0-9]+ \(set_property\): |   Unsetting the 'GENERATED' property is not allowed under CMP0163! | This warning is for project developers\.  Use -Wno-author to suppress it\. | `.

## Dependencies
Depends on the sibling test driver with the same stem plus any common included CMake fragments that actually emit the diagnostics.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
Serves as the regression oracle for policy mode differences such as OLD deprecation warnings, WARN policy notices, NEW hard errors, or generated-file property traces.

## Risks
These files are brittle by design: line wording, path formatting, stack depth, and platform-specific noise can all invalidate the regex if CMake message formatting changes.

## Test/Build Signals
Signal shape: 55 lines and 2583 characters. The preview shows expected stderr content `^(CMake Warning \(author\) at subdir-Common-Test15/CMakeLists\.txt:[0-9]+ \(set_property\): |   Unsetting the 'GENERATED' property is not allowed under CMP0163! | This warning is for project developers\.  Use -Wno-author to suppress it\. | `.
Listed source size: 2583 bytes.
