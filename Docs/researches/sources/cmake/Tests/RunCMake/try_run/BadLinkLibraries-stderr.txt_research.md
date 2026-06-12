# Research: sources/cmake/Tests/RunCMake/try_run/BadLinkLibraries-stderr.txt

## Purpose
This file is the expected stderr fixture for `BadLinkLibraries` in RunCMake `try_run()` coverage. It records the diagnostic shape the harness should observe, usually as a regex so transient paths and scratch directory names can vary.

## Important APIs/Data Structures
- The dominant structure is an ordered stream-matching fixture. In many cases it is a regex rather than a literal transcript so ephemeral paths and target hashes can float.
- Salient tokens from the file: `Error`, `BadLinkLibraries`, `cmake:`, `try_run`, `Only`, `libraries`, `may`, `used`.
- Related case artifacts in the same directory: `BadLinkLibraries-result.txt`, `BadLinkLibraries.cmake`, `BinDirEmpty-result.txt`, `BinDirEmpty-stderr.txt`, `BinDirEmpty.cmake`, `BinDirRelative-result.txt`.

## Control Flow
There is no executable control flow inside the file. The harness loads it after running the paired scenario and compares the file content against observed result, stdout, stderr, or configure-log output in order.

## Dependencies
- The primary dependency is the paired test case `BadLinkLibraries`, usually represented by a sibling `.cmake` script and companion source fixture files.
- Local related files from the same subset: `BadLinkLibraries-result.txt`, `BadLinkLibraries.cmake`, `BinDirEmpty-result.txt`, `BinDirEmpty-stderr.txt`, `BinDirEmpty.cmake`, `BinDirRelative-result.txt`.
- The harness also depends on CMake preserving enough diagnostic stability for these patterns or literals to remain meaningful across generators and platforms.

## Integration Points
- The RunCMake harness reads this file as the golden expectation for `BadLinkLibraries` after invoking the sibling case script.
- Closest same-subset handoff points: `BadLinkLibraries-result.txt`, `BadLinkLibraries.cmake`, `BinDirEmpty-result.txt`, `BinDirEmpty-stderr.txt`, `BinDirEmpty.cmake`, `BinDirRelative-result.txt`.
- At the suite level, it contributes to RunCMake `try_run()` coverage.

## Risks
- The file is brittle to wording changes, path formatting, scratch-directory naming, and generator-specific output differences; regexes reduce but do not eliminate that risk.

## Test/Build Signals
- The asserted signal is a stderr match, often a regex that tolerates variable paths but requires the same failure class and call stack context.
