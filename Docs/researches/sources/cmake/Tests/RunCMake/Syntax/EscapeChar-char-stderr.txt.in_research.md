# Research: sources/cmake/Tests/RunCMake/Syntax/EscapeChar-char-stderr.txt.in

## Purpose
Text fixture for the `Syntax` suite. It serves as text fixture consumed verbatim by the surrounding RunCMake test logic.

## Important APIs/Data Structures
- Key payload fragments/tokens: `CMake Error at EscapeChar-@char@-@testnum@.cmake:1 \(message`, `Syntax error in cmake code at`, `.*/Tests/RunCMake/Syntax/EscapeChar-@char@-@testnum@.cmake:1`, `when parsing string`, `-->\\@char@<--`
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
- Build/test signal: 12 lines (8 non-empty); success comes from exact or regex-based comparison during configure/build/install verification.
