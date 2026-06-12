# Research: sources/cmake/Tests/RunCMake/VerifyHeaderSets/VerifyPrivateHeaderSetsNonexistent-stderr.txt

## Purpose
This file is a golden expected stderr snapshot for the `VerifyPrivateHeaderSetsNonexistent-stderr` case in `VerifyHeaderSets` and anchors output-sensitive regression checks.

## Important APIs/Data Structures
No callable APIs are defined; the artifact is line-oriented reference data. Key tokens present: PRIVATE_HEADER_SETS_TO_VERIFY, PRIVATE.

## Control Flow
There is no executable control flow in the artifact itself; the harness compares this snapshot against actual command output, generated file content, or exit-state results.

## Dependencies
Sibling case artifacts: VerifyPrivateHeaderSetsNonexistent-result.txt, VerifyPrivateHeaderSetsNonexistent.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VerifyHeaderSets/RunCMakeTest.cmake`

## Integration Points
It serves as oracle data for sibling `*-check.cmake` scripts or the RunCMake result matcher, tying the case to exact diagnostics or return codes.

## Risks
The main risk is expectation drift: diagnostic wording, path formatting, generator-specific noise, or exit statuses can change across toolchain updates and invalidate the snapshot.

## Test/Build Signals
Local companions: VerifyPrivateHeaderSetsNonexistent-result.txt, VerifyPrivateHeaderSetsNonexistent.cmake File snapshot: ^CMake Error in CMakeLists\.txt: Property PRIVATE_HEADER_SETS_TO_VERIFY of target "nonexistent" contained the following header sets that are nonexistent or not PRIVATE: b c CMake Generate step failed\. Build files cannot be regenerated correctly\.$
