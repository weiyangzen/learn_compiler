# Research: sources/cmake/Tests/RunCMake/try_compile/RerunCMake-stdout.txt

## Purpose
This file is the expected stdout fixture for `RerunCMake` in RunCMake `try_compile()` coverage. It captures the user-visible messages or report fragments that prove the scenario executed the intended branch.

## Important APIs/Data Structures
- The dominant structure is an ordered stream-matching fixture. In many cases it is a regex rather than a literal transcript so ephemeral paths and target hashes can float.
- Salient tokens from the file: `Configuring`, `done`, `Generating`, `have`, `been`, `written`, `to:`, `RunCMake`.
- Related case artifacts in the same directory: `RerunCMake-nowork-ninja-no-console-stdout.txt`, `RerunCMake-rerun-ninja-no-console-stdout.txt`, `RerunCMake-rerun-stderr.txt`, `RerunCMake-rerun-stdout.txt`, `RerunCMake-stderr.txt`, `RerunCMake.cmake`.

## Control Flow
There is no executable control flow inside the file. The harness loads it after running the paired scenario and compares the file content against observed result, stdout, stderr, or configure-log output in order.

## Dependencies
- The primary dependency is the paired test case `RerunCMake`, usually represented by a sibling `.cmake` script and companion source fixture files.
- Local related files from the same subset: `RerunCMake-nowork-ninja-no-console-stdout.txt`, `RerunCMake-rerun-ninja-no-console-stdout.txt`, `RerunCMake-rerun-stderr.txt`, `RerunCMake-rerun-stdout.txt`, `RerunCMake-stderr.txt`, `RerunCMake.cmake`.
- The harness also depends on CMake preserving enough diagnostic stability for these patterns or literals to remain meaningful across generators and platforms.

## Integration Points
- The RunCMake harness reads this file as the golden expectation for `RerunCMake` after invoking the sibling case script.
- Closest same-subset handoff points: `RerunCMake-nowork-ninja-no-console-stdout.txt`, `RerunCMake-rerun-ninja-no-console-stdout.txt`, `RerunCMake-rerun-stderr.txt`, `RerunCMake-rerun-stdout.txt`, `RerunCMake-stderr.txt`, `RerunCMake.cmake`.
- At the suite level, it contributes to RunCMake `try_compile()` coverage.

## Risks
- The file is brittle to wording changes, path formatting, scratch-directory naming, and generator-specific output differences; regexes reduce but do not eliminate that risk.

## Test/Build Signals
- The asserted signal is stdout content: status messages, variable dumps, or reporting text that prove the intended branch executed.
