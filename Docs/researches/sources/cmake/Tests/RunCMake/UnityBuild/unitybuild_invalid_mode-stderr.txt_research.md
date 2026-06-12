# Research: sources/cmake/Tests/RunCMake/UnityBuild/unitybuild_invalid_mode-stderr.txt

## Purpose
This file is a golden expected stderr snapshot for the `unitybuild_invalid_mode-stderr` case in `UnityBuild` and anchors output-sensitive regression checks.

## Important APIs/Data Structures
No callable APIs are defined; the artifact is line-oriented reference data. Key tokens present: UNITY_BUILD_MODE, INVALID, BATCH, GROUP.

## Control Flow
There is no executable control flow in the artifact itself; the harness compares this snapshot against actual command output, generated file content, or exit-state results.

## Dependencies
Sibling case artifacts: unitybuild_invalid_mode-result.txt, unitybuild_invalid_mode.cmake

## Integration Points
It serves as oracle data for sibling `*-check.cmake` scripts or the RunCMake result matcher, tying the case to exact diagnostics or return codes.

## Risks
The main risk is expectation drift: diagnostic wording, path formatting, generator-specific noise, or exit statuses can change across toolchain updates and invalidate the snapshot.

## Test/Build Signals
Local companions: unitybuild_invalid_mode-result.txt, unitybuild_invalid_mode.cmake File snapshot: ^CMake Error in CMakeLists\.txt: Invalid UNITY_BUILD_MODE value of INVALID assigned to target tgt\. Acceptable values are BATCH and GROUP\. .* CMake Generate step failed\. Build files cannot be regenerated correctly\.$
