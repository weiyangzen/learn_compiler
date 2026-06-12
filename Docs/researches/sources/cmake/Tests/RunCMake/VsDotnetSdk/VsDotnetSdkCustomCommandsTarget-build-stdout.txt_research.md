# Research: sources/cmake/Tests/RunCMake/VsDotnetSdk/VsDotnetSdkCustomCommandsTarget-build-stdout.txt

## Purpose
This file is a golden expected stdout snapshot for the `VsDotnetSdkCustomCommandsTarget-build-stdout` case in `VsDotnetSdk` and anchors output-sensitive regression checks.

## Important APIs/Data Structures
No callable APIs are defined; the artifact is line-oriented reference data. Key tokens present: none.

## Control Flow
There is no executable control flow in the artifact itself; the harness compares this snapshot against actual command output, generated file content, or exit-state results.

## Dependencies
Sibling case artifacts: VsDotnetSdkCustomCommandsTarget.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VsDotnetSdk/RunCMakeTest.cmake`

## Integration Points
It serves as oracle data for sibling `*-check.cmake` scripts or the RunCMake result matcher, tying the case to exact diagnostics or return codes.

## Risks
The main risk is expectation drift: diagnostic wording, path formatting, generator-specific noise, or exit statuses can change across toolchain updates and invalidate the snapshot.

## Test/Build Signals
Local companions: VsDotnetSdkCustomCommandsTarget.cmake File snapshot: .*"This should happen!".*
