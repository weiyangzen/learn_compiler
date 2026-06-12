# Research: sources/cmake/Tests/RunCMake/CMP0156/CMP0156-OLD-AppleClang-build-stdout.txt

## Purpose
Golden stdout pattern for `CMP0156-OLD-AppleClang-build` in the RunCMake policy suite. It captures the exact diagnostic family, warning mode, or generated-property trace the test expects.

## Important APIs/Data Structures
No executable APIs; the data structure is a regex-oriented golden transcript checked by RunCMake's output matcher. Visible command names inside the transcript include: s.
Policy markers visible in this file: None declared in this file.

## Control Flow
During test execution, the paired `.cmake` file triggers configure or build behavior, and the harness compares actual stdout against this stored pattern. Preview: `[^ | ]*ld: warning: ignoring duplicate libraries: '[^']*liblib1\.a', '[^']*liblib2\.a' | ld: fatal warning\(s\) induced error \(-fatal_warnings\) | [^`.

## Dependencies
Depends on the sibling test driver with the same stem plus any common included CMake fragments that actually emit the diagnostics.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
Serves as the regression oracle for policy mode differences such as OLD deprecation warnings, WARN policy notices, NEW hard errors, or generated-file property traces.

## Risks
These files are brittle by design: line wording, path formatting, stack depth, and platform-specific noise can all invalidate the regex if CMake message formatting changes.

## Test/Build Signals
Signal shape: 5 lines and 234 characters. The preview shows expected stdout content `[^ | ]*ld: warning: ignoring duplicate libraries: '[^']*liblib1\.a', '[^']*liblib2\.a' | ld: fatal warning\(s\) induced error \(-fatal_warnings\) | [^`.
Listed source size: 234 bytes.
