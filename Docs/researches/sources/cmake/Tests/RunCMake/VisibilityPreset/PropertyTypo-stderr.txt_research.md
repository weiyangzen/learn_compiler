# Research: sources/cmake/Tests/RunCMake/VisibilityPreset/PropertyTypo-stderr.txt

## Purpose
This file is a golden expected stderr snapshot for the `PropertyTypo-stderr` case in `VisibilityPreset` and anchors output-sensitive regression checks.

## Important APIs/Data Structures
No callable APIs are defined; the artifact is line-oriented reference data. Key tokens present: CXX_VISIBILITY_PRESET.

## Control Flow
There is no executable control flow in the artifact itself; the harness compares this snapshot against actual command output, generated file content, or exit-state results.

## Dependencies
Sibling case artifacts: PropertyTypo-result.txt, PropertyTypo.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VisibilityPreset/RunCMakeTest.cmake`

## Integration Points
It serves as oracle data for sibling `*-check.cmake` scripts or the RunCMake result matcher, tying the case to exact diagnostics or return codes.

## Risks
The main risk is expectation drift: diagnostic wording, path formatting, generator-specific noise, or exit statuses can change across toolchain updates and invalidate the snapshot.

## Test/Build Signals
Local companions: PropertyTypo-result.txt, PropertyTypo.cmake File snapshot: CMake Error: Target visibility_preset uses unsupported value \"hiden\" for CXX_VISIBILITY_PRESET\. The supported values are: default, hidden, protected, and internal\.
