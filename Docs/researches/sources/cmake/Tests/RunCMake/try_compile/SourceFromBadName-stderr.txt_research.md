# Research: sources/cmake/Tests/RunCMake/try_compile/SourceFromBadName-stderr.txt

## Purpose
This file is the expected stderr fixture for `SourceFromBadName` in RunCMake `try_compile()` coverage. It records the diagnostic shape the harness should observe, usually as a regex so transient paths and scratch directory names can vary.

## Important APIs/Data Structures
- The dominant structure is an ordered stream-matching fixture. In many cases it is a regex rather than a literal transcript so ephemeral paths and target hashes can float.
- Salient tokens from the file: `Error`, `SourceFromBadName`, `cmake:`, `try_compile`, `SOURCE_FROM_CONTENT`, `given`, `invalid`, `filename`.
- Related case artifacts in the same directory: `SourceFromBadName-config.txt`, `SourceFromBadName-result.txt`, `SourceFromBadName.cmake`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`.

## Control Flow
There is no executable control flow inside the file. The harness loads it after running the paired scenario and compares the file content against observed result, stdout, stderr, or configure-log output in order.

## Dependencies
- The primary dependency is the paired test case `SourceFromBadName`, usually represented by a sibling `.cmake` script and companion source fixture files.
- Local related files from the same subset: `SourceFromBadName-config.txt`, `SourceFromBadName-result.txt`, `SourceFromBadName.cmake`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`.
- The harness also depends on CMake preserving enough diagnostic stability for these patterns or literals to remain meaningful across generators and platforms.

## Integration Points
- The RunCMake harness reads this file as the golden expectation for `SourceFromBadName` after invoking the sibling case script.
- Closest same-subset handoff points: `SourceFromBadName-config.txt`, `SourceFromBadName-result.txt`, `SourceFromBadName.cmake`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`.
- At the suite level, it contributes to RunCMake `try_compile()` coverage.

## Risks
- The file is brittle to wording changes, path formatting, scratch-directory naming, and generator-specific output differences; regexes reduce but do not eliminate that risk.

## Test/Build Signals
- The asserted signal is a stderr match, often a regex that tolerates variable paths but requires the same failure class and call stack context.
