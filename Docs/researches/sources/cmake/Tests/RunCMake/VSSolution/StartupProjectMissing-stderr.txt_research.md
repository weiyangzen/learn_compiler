# Research: sources/cmake/Tests/RunCMake/VSSolution/StartupProjectMissing-stderr.txt

## Purpose
This file is a golden expected stderr snapshot for the `StartupProjectMissing-stderr` case in `VSSolution` and anchors output-sensitive regression checks.

## Important APIs/Data Structures
No callable APIs are defined; the artifact is line-oriented reference data. Key tokens present: VS_STARTUP_PROJECT.

## Control Flow
There is no executable control flow in the artifact itself; the harness compares this snapshot against actual command output, generated file content, or exit-state results.

## Dependencies
Sibling case artifacts: StartupProjectMissing-check-sln.cmake, StartupProjectMissing-check-slnx.cmake, StartupProjectMissing-check.cmake, StartupProjectMissing.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VSSolution/RunCMakeTest.cmake`

## Integration Points
It serves as oracle data for sibling `*-check.cmake` scripts or the RunCMake result matcher, tying the case to exact diagnostics or return codes.

## Risks
The main risk is expectation drift: diagnostic wording, path formatting, generator-specific noise, or exit statuses can change across toolchain updates and invalidate the snapshot.

## Test/Build Signals
Local companions: StartupProjectMissing-check-sln.cmake, StartupProjectMissing-check-slnx.cmake, StartupProjectMissing-check.cmake, StartupProjectMissing.cmake File snapshot: ^CMake Warning \(author\) in CMakeLists\.txt: Directory property VS_STARTUP_PROJECT specifies target 'DoesNotExist' that does not exist\. Ignoring\. This warning is for project developers\. Use -Wno-author to suppress it\.$
