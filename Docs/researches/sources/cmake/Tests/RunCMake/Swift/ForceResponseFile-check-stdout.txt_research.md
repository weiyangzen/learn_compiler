# Research: sources/cmake/Tests/RunCMake/Swift/ForceResponseFile-check-stdout.txt

## Purpose
Text fixture for the `Swift` suite. It serves as expected stdout fixture for a RunCMake configure/build/check case.

## Important APIs/Data Structures
- Key payload fragments/tokens: `swiftc(\.exe)?"? -j [0-9]+ -num-threads [0-9]+ -c @CMakeFile`, `.*swiftc(\.exe)?"? -emit-library -static -o (Debug(/|\\))?(l`
- Important data structure is the raw line-oriented payload; ordering, spacing, and punctuation are usually significant because the harness compares text literally or with narrow regex matching.

## Control Flow
- The file has no executable control flow. The surrounding RunCMake logic reads it as expected output, parser input, or install/package metadata and then branches based on comparison success or failure.

## Dependencies
- It depends on the associated case script and RunCMake harness conventions for naming expected output fixtures.
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`

## Integration Points
- Integration happens through literal file reads by the suite runner, build verification script, or parser under test. This makes byte-for-byte stability part of the public contract.

## Risks
- Golden text fixtures are brittle to wording, path normalization, line-ending changes, and version churn. Even semantically harmless diagnostic changes can invalidate the test.

## Test/Build Signals
- Build/test signal: 2 lines (2 non-empty); success comes from exact or regex-based comparison during configure/build/install verification.
