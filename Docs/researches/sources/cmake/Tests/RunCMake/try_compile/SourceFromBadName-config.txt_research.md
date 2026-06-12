# Research: sources/cmake/Tests/RunCMake/try_compile/SourceFromBadName-config.txt

## Purpose
This file is the expected configure-log fixture for `SourceFromBadName` in RunCMake `try_compile()` coverage. It describes the structured event stream that CMake should write while probing the toolchain or running a nested `try_compile()`/`try_run()` step.

## Important APIs/Data Structures
- The dominant data structure is the configure-log event stream, typically keyed by fields such as `events`, `kind`, `backtrace`, `directories`, `cmakeVariables`, and `buildResult`.
- Salient tokens from the file: `events:`, `kind:`, `message-v1`, `backtrace:`, `message:`, `find-v1`, `mode:`, `variable:`.
- Related case artifacts in the same directory: `SourceFromBadName-result.txt`, `SourceFromBadName-stderr.txt`, `SourceFromBadName.cmake`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`.

## Control Flow
There is no executable control flow inside the file. The harness loads it after running the paired scenario and compares the file content against observed result, stdout, stderr, or configure-log output in order.

## Dependencies
- The primary dependency is the paired test case `SourceFromBadName`, usually represented by a sibling `.cmake` script and companion source fixture files.
- Local related files from the same subset: `SourceFromBadName-result.txt`, `SourceFromBadName-stderr.txt`, `SourceFromBadName.cmake`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`.
- The harness also depends on CMake preserving enough diagnostic stability for these patterns or literals to remain meaningful across generators and platforms.

## Integration Points
- The RunCMake harness reads this file as the golden expectation for `SourceFromBadName` after invoking the sibling case script.
- Closest same-subset handoff points: `SourceFromBadName-result.txt`, `SourceFromBadName-stderr.txt`, `SourceFromBadName.cmake`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`.
- At the suite level, it contributes to RunCMake `try_compile()` coverage.

## Risks
- The file is brittle to wording changes, path formatting, scratch-directory naming, and generator-specific output differences; regexes reduce but do not eliminate that risk.

## Test/Build Signals
- The asserted signal is the configure-log event sequence and field content, especially backtraces, recorded checks, and build result codes.
