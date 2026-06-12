# Research: sources/cmake/Tests/RunCMake/try_run/NoCompileOutputVariable-result.txt

## Purpose
This file is the expected result-value fixture for `NoCompileOutputVariable` in RunCMake `try_run()` coverage. It encodes the pass/fail status that the RunCMake harness compares against the actual command outcome.

## Important APIs/Data Structures
- The dominant structure is a literal result token, usually a small numeric or boolean-like value consumed by the RunCMake harness.
- Salient tokens from the file: the content is intentionally tiny, so the semantics come from the file name and paired test case.
- Related case artifacts in the same directory: `NoCompileOutputVariable-stderr.txt`, `NoCompileOutputVariable.cmake`, `BadLinkLibraries-result.txt`, `BadLinkLibraries-stderr.txt`, `BadLinkLibraries.cmake`, `BinDirEmpty-result.txt`.

## Control Flow
There is no executable control flow inside the file. The harness loads it after running the paired scenario and compares the file content against observed result, stdout, stderr, or configure-log output in order.

## Dependencies
- The primary dependency is the paired test case `NoCompileOutputVariable`, usually represented by a sibling `.cmake` script and companion source fixture files.
- Local related files from the same subset: `NoCompileOutputVariable-stderr.txt`, `NoCompileOutputVariable.cmake`, `BadLinkLibraries-result.txt`, `BadLinkLibraries-stderr.txt`, `BadLinkLibraries.cmake`, `BinDirEmpty-result.txt`.
- The harness also depends on CMake preserving enough diagnostic stability for these patterns or literals to remain meaningful across generators and platforms.

## Integration Points
- The RunCMake harness reads this file as the golden expectation for `NoCompileOutputVariable` after invoking the sibling case script.
- Closest same-subset handoff points: `NoCompileOutputVariable-stderr.txt`, `NoCompileOutputVariable.cmake`, `BadLinkLibraries-result.txt`, `BadLinkLibraries-stderr.txt`, `BadLinkLibraries.cmake`, `BinDirEmpty-result.txt`.
- At the suite level, it contributes to RunCMake `try_run()` coverage.

## Risks
- A single-token result fixture can hide why behavior changed; when a scenario flips from success to failure the companion stderr/stdout files carry the real diagnostic value.

## Test/Build Signals
- The asserted signal is the literal result value `1`, which the harness compares against the actual case outcome.
