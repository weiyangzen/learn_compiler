# Research: sources/cmake/Tests/RunCMake/CMP0153/CMP0153-NEW-stderr.txt

## Purpose
Golden stderr pattern for `CMP0153-NEW` in the RunCMake policy suite. It captures the exact diagnostic family, warning mode, or generated-property trace the test expects.

## Important APIs/Data Structures
No executable APIs; the data structure is a regex-oriented golden transcript checked by RunCMake's output matcher. Visible command names inside the transcript include: exec_program.
Policy markers visible in this file: CMP0153

## Control Flow
During test execution, the paired `.cmake` file triggers configure or build behavior, and the harness compares actual stderr against this stored pattern. Preview: `^CMake Error at [^ | ]*/Tests/RunCMake/CMP0153/CMP0153-NEW\.cmake:[0-9]+ \(exec_program\): |   The exec_program command should not be called; see CMP0153\.  Use |   execute_process\(\) instead\.$`.

## Dependencies
Depends on the sibling test driver with the same stem plus any common included CMake fragments that actually emit the diagnostics.
Same-stem sibling artifacts in the listed batch: No same-stem sibling artifacts.

## Integration Points
Serves as the regression oracle for policy mode differences such as OLD deprecation warnings, WARN policy notices, NEW hard errors, or generated-file property traces.

## Risks
These files are brittle by design: line wording, path formatting, stack depth, and platform-specific noise can all invalidate the regex if CMake message formatting changes.

## Test/Build Signals
Signal shape: 4 lines and 190 characters. The preview shows expected stderr content `^CMake Error at [^ | ]*/Tests/RunCMake/CMP0153/CMP0153-NEW\.cmake:[0-9]+ \(exec_program\): |   The exec_program command should not be called; see CMP0153\.  Use |   execute_process\(\) instead\.$`.
Listed source size: 190 bytes.
