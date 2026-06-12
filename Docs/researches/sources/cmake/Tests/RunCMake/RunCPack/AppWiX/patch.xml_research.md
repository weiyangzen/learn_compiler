# Research: sources/cmake/Tests/RunCMake/RunCPack/AppWiX/patch.xml

## Purpose
Text fixture for the `RunCPack` suite. It serves as text fixture consumed verbatim by the surrounding RunCMake test logic.

## Important APIs/Data Structures
- Key payload fragments/tokens: `<CPackWiXPatch>`, `<CPackWiXFragment Id="CM_CP_applications.bin.my_libapp.exe">`, `<Environment Id="MyEnvironment" Action="set"`, `Name="CPackWiXGeneratorTest"`, `Value="CPackWiXGeneratorTest"/>`
- Important data structure is the raw line-oriented payload; ordering, spacing, and punctuation are usually significant because the harness compares text literally or with narrow regex matching.

## Control Flow
- The file has no executable control flow. The surrounding RunCMake logic reads it as expected output, parser input, or install/package metadata and then branches based on comparison success or failure.

## Dependencies
- It depends on the associated case script and RunCMake harness conventions for naming expected output fixtures.
- Listed sibling integration files: `CMakeLists.txt`

## Integration Points
- Integration happens through literal file reads by the suite runner, build verification script, or parser under test. This makes byte-for-byte stability part of the public contract.

## Risks
- Golden text fixtures are brittle to wording, path normalization, line-ending changes, and version churn. Even semantically harmless diagnostic changes can invalidate the test.

## Test/Build Signals
- Build/test signal: 7 lines (7 non-empty); success comes from exact or regex-based comparison during configure/build/install verification.
