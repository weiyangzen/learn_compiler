# Research: sources/cmake/Tests/RunCMake/TargetProperties/Deprecation-stderr.txt

## Purpose
Text fixture for the `TargetProperties` suite. It serves as expected stderr fixture for a negative or warning-oriented RunCMake case.

## Important APIs/Data Structures
- Key payload fragments/tokens: `^CMake Warning \(author\) at Deprecation\.cmake:[0-9]+ \(tar`, `The library that is being linked to, testLibDeprecation, is `, `deprecated by the owner\.  The message provided by the devel`, `Deprecated version:`, `This is a long line of preformatted text that would otherwis`
- Important data structure is the raw line-oriented payload; ordering, spacing, and punctuation are usually significant because the harness compares text literally or with narrow regex matching.

## Control Flow
- The file has no executable control flow. The surrounding RunCMake logic reads it as expected output, parser input, or install/package metadata and then branches based on comparison success or failure.

## Dependencies
- It depends on the associated case script and RunCMake harness conventions for naming expected output fixtures.
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`, `Deprecation.cmake`

## Integration Points
- Integration happens through literal file reads by the suite runner, build verification script, or parser under test. This makes byte-for-byte stability part of the public contract.

## Risks
- Golden text fixtures are brittle to wording, path normalization, line-ending changes, and version churn. Even semantically harmless diagnostic changes can invalidate the test.

## Test/Build Signals
- Build/test signal: 13 lines (9 non-empty); success comes from exact or regex-based comparison during configure/build/install verification.
