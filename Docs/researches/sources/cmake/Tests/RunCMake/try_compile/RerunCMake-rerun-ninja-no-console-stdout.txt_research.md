# Research: sources/cmake/Tests/RunCMake/try_compile/RerunCMake-rerun-ninja-no-console-stdout.txt

## Purpose
This file is the expected stdout fixture for `RerunCMake-rerun-ninja-no-console` in RunCMake `try_compile()` coverage. It captures the user-visible messages or report fragments that prove the scenario executed the intended branch.

## Important APIs/Data Structures
- The dominant structure is an ordered stream-matching fixture. In many cases it is a regex rather than a literal transcript so ephemeral paths and target hashes can float.
- Salient tokens from the file: `Running`, `RerunCMake`, `Configuring`, `done`, `Generating`, `have`, `been`, `written`.
- Related case artifacts in the same directory: `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`, `CopyFileConfig.cmake`, `CopyFileErrorNoCopyFile-result.txt`.

## Control Flow
There is no executable control flow inside the file. The harness loads it after running the paired scenario and compares the file content against observed result, stdout, stderr, or configure-log output in order.

## Dependencies
- The primary dependency is the paired test case `RerunCMake-rerun-ninja-no-console`, usually represented by a sibling `.cmake` script and companion source fixture files.
- Local related files from the same subset: `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`, `CopyFileConfig.cmake`, `CopyFileErrorNoCopyFile-result.txt`.
- The harness also depends on CMake preserving enough diagnostic stability for these patterns or literals to remain meaningful across generators and platforms.

## Integration Points
- The RunCMake harness reads this file as the golden expectation for `RerunCMake-rerun-ninja-no-console` after invoking the sibling case script.
- Closest same-subset handoff points: `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`, `CopyFileConfig.cmake`, `CopyFileErrorNoCopyFile-result.txt`.
- At the suite level, it contributes to RunCMake `try_compile()` coverage.

## Risks
- The file is brittle to wording changes, path formatting, scratch-directory naming, and generator-specific output differences; regexes reduce but do not eliminate that risk.

## Test/Build Signals
- The asserted signal is stdout content: status messages, variable dumps, or reporting text that prove the intended branch executed.
