# Research: sources/cmake/Tests/RunCMake/Swift/SwiftLibraryModuleCommand-check-stdout.txt

## Purpose
Text fixture for the `Swift` suite. It serves as expected stdout fixture for a RunCMake configure/build/check case.

## Important APIs/Data Structures
- Key payload fragments/tokens: `.*swiftc(\.exe)?"? [^`, `]* -parse-as-library -static[^`, `]* -module-name StaticLibrary [^`, `]* -emit-module -emit-module-path (Debug/|Release/)?StaticLi`, `]*`
- Important data structure is the raw line-oriented payload; ordering, spacing, and punctuation are usually significant because the harness compares text literally or with narrow regex matching.

## Control Flow
- The file has no executable control flow. The surrounding RunCMake logic reads it as expected output, parser input, or install/package metadata and then branches based on comparison success or failure.

## Dependencies
- It depends on the associated case script and RunCMake harness conventions for naming expected output fixtures.
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`, `SwiftLibraryModuleCommand-check-stdout-darwin.txt`, `SwiftLibraryModuleCommand-check-stdout-windows.txt`

## Integration Points
- Integration happens through literal file reads by the suite runner, build verification script, or parser under test. This makes byte-for-byte stability part of the public contract.

## Risks
- Golden text fixtures are brittle to wording, path normalization, line-ending changes, and version churn. Even semantically harmless diagnostic changes can invalidate the test.

## Test/Build Signals
- Build/test signal: 20 lines (20 non-empty); success comes from exact or regex-based comparison during configure/build/install verification.
