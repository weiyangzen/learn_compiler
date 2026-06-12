# Research: sources/cmake/Tests/RunCMake/try_compile/ISPCTargets-stdout.txt

## Purpose
This file is the expected stdout fixture for `ISPCTargets` in RunCMake `try_compile()` coverage. It captures the user-visible messages or report fragments that prove the scenario executed the intended branch.

## Important APIs/Data Structures
- The dominant structure is an ordered stream-matching fixture. In many cases it is a regex rather than a literal transcript so ephemeral paths and target hashes can float.
- Salient tokens from the file: `Detecting`, `ISPC`, `compiler`, `ABI`, `info`, `done.`.
- Related case artifacts in the same directory: `ISPCTargets-stderr.txt`, `ISPCTargets.cmake`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`.

## Control Flow
There is no executable control flow inside the file. The harness loads it after running the paired scenario and compares the file content against observed result, stdout, stderr, or configure-log output in order.

## Dependencies
- The primary dependency is the paired test case `ISPCTargets`, usually represented by a sibling `.cmake` script and companion source fixture files.
- Local related files from the same subset: `ISPCTargets-stderr.txt`, `ISPCTargets.cmake`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`.
- The harness also depends on CMake preserving enough diagnostic stability for these patterns or literals to remain meaningful across generators and platforms.

## Integration Points
- The RunCMake harness reads this file as the golden expectation for `ISPCTargets` after invoking the sibling case script.
- Closest same-subset handoff points: `ISPCTargets-stderr.txt`, `ISPCTargets.cmake`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`.
- At the suite level, it contributes to RunCMake `try_compile()` coverage.

## Risks
- The file is brittle to wording changes, path formatting, scratch-directory naming, and generator-specific output differences; regexes reduce but do not eliminate that risk.

## Test/Build Signals
- The asserted signal is stdout content: status messages, variable dumps, or reporting text that prove the intended branch executed.
