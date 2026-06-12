# Research: sources/cmake/Tests/RunCMake/try_run/BinDirEmpty-stderr.txt

## Purpose
This file is the expected stderr fixture for `BinDirEmpty` in RunCMake `try_run()` coverage. It records the diagnostic shape the harness should observe, usually as a regex so transient paths and scratch directory names can vary.

## Important APIs/Data Structures
- The dominant structure is an ordered stream-matching fixture. In many cases it is a regex rather than a literal transcript so ephemeral paths and target hashes can float.
- Salient tokens from the file: `Error`, `BinDirEmpty`, `cmake:`, `try_run`, `bindir`, `specified`, `Call`, `Stack`.
- Related case artifacts in the same directory: `BinDirEmpty-result.txt`, `BinDirEmpty.cmake`, `BadLinkLibraries-result.txt`, `BadLinkLibraries-stderr.txt`, `BadLinkLibraries.cmake`, `BinDirRelative-result.txt`.

## Control Flow
There is no executable control flow inside the file. The harness loads it after running the paired scenario and compares the file content against observed result, stdout, stderr, or configure-log output in order.

## Dependencies
- The primary dependency is the paired test case `BinDirEmpty`, usually represented by a sibling `.cmake` script and companion source fixture files.
- Local related files from the same subset: `BinDirEmpty-result.txt`, `BinDirEmpty.cmake`, `BadLinkLibraries-result.txt`, `BadLinkLibraries-stderr.txt`, `BadLinkLibraries.cmake`, `BinDirRelative-result.txt`.
- The harness also depends on CMake preserving enough diagnostic stability for these patterns or literals to remain meaningful across generators and platforms.

## Integration Points
- The RunCMake harness reads this file as the golden expectation for `BinDirEmpty` after invoking the sibling case script.
- Closest same-subset handoff points: `BinDirEmpty-result.txt`, `BinDirEmpty.cmake`, `BadLinkLibraries-result.txt`, `BadLinkLibraries-stderr.txt`, `BadLinkLibraries.cmake`, `BinDirRelative-result.txt`.
- At the suite level, it contributes to RunCMake `try_run()` coverage.

## Risks
- The file is brittle to wording changes, path formatting, scratch-directory naming, and generator-specific output differences; regexes reduce but do not eliminate that risk.

## Test/Build Signals
- The asserted signal is a stderr match, often a regex that tolerates variable paths but requires the same failure class and call stack context.
