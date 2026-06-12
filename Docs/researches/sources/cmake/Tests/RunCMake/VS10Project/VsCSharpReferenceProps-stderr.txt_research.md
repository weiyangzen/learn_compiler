# Research: sources/cmake/Tests/RunCMake/VS10Project/VsCSharpReferenceProps-stderr.txt

## Purpose
This file is a golden expected stderr snapshot for the `VsCSharpReferenceProps-stderr` case in `VS10Project` and anchors output-sensitive regression checks.

## Important APIs/Data Structures
No callable APIs are defined; the artifact is line-oriented reference data. Key tokens present: STATIC_LIBRARY, SHARED.

## Control Flow
There is no executable control flow in the artifact itself; the harness compares this snapshot against actual command output, generated file content, or exit-state results.

## Dependencies
Sibling case artifacts: VsCSharpReferenceProps-check.cmake, VsCSharpReferenceProps.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It serves as oracle data for sibling `*-check.cmake` scripts or the RunCMake result matcher, tying the case to exact diagnostics or return codes.

## Risks
The main risk is expectation drift: diagnostic wording, path formatting, generator-specific noise, or exit statuses can change across toolchain updates and invalidate the snapshot.

## Test/Build Signals
Local companions: VsCSharpReferenceProps-check.cmake, VsCSharpReferenceProps.cmake File snapshot: ^CMake Warning \(deprecated\) in CMakeLists\.txt: The C# target "foo2" is of type STATIC_LIBRARY\. This is discouraged \(and may be disabled in future\)\. Make it a SHARED library instead\. This warning is for project developers\. Use -Wno-author or -Wno-depre
