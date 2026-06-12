# Research: sources/cmake/Tests/RunCMake/Policy/VersionLowerThan2_4-stderr.txt

## Purpose
Text fixture for the `Policy` suite. It serves as expected stderr fixture for a negative or warning-oriented RunCMake case.

## Important APIs/Data Structures
- Key payload fragments/tokens: `CMake Error at VersionLowerThan2_4\.cmake:[0-9]+ \(cmake_pol`, `Compatibility with CMake < 2\.4 is not supported by CMake >=`, `compatibility with older versions please use any CMake 2\.8\`, `lower\.`, `Call Stack \(most recent call first\):`
- Important data structure is the raw line-oriented payload; ordering, spacing, and punctuation are usually significant because the harness compares text literally or with narrow regex matching.

## Control Flow
- The file has no executable control flow. The surrounding RunCMake logic reads it as expected output, parser input, or install/package metadata and then branches based on comparison success or failure.

## Dependencies
- It depends on the associated case script and RunCMake harness conventions for naming expected output fixtures.
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`, `VersionLowerThan2_4-result.txt`, `VersionLowerThan2_4.cmake`

## Integration Points
- Integration happens through literal file reads by the suite runner, build verification script, or parser under test. This makes byte-for-byte stability part of the public contract.

## Risks
- Golden text fixtures are brittle to wording, path normalization, line-ending changes, and version churn. Even semantically harmless diagnostic changes can invalidate the test.

## Test/Build Signals
- Build/test signal: 6 lines (6 non-empty); success comes from exact or regex-based comparison during configure/build/install verification.
