# Research: sources/cmake/Tests/RunCMake/UseSWIG/CMP0086-OLD-stderr.txt

## Purpose
This file is a golden expected stderr snapshot for the `CMP0086-OLD-stderr` case in `UseSWIG` and anchors output-sensitive regression checks.

## Important APIs/Data Structures
No callable APIs are defined; the artifact is line-oriented reference data. Key tokens present: CMP0086, OLD, NEW.

## Control Flow
There is no executable control flow in the artifact itself; the harness compares this snapshot against actual command output, generated file content, or exit-state results.

## Dependencies
Sibling case artifacts: CMP0086-OLD-build-check.cmake, CMP0086-OLD.cmake Nearest harness: `sources/cmake/Tests/RunCMake/UseSWIG/RunCMakeTest.cmake`

## Integration Points
It serves as oracle data for sibling `*-check.cmake` scripts or the RunCMake result matcher, tying the case to exact diagnostics or return codes.

## Risks
The main risk is expectation drift: diagnostic wording, path formatting, generator-specific noise, or exit statuses can change across toolchain updates and invalidate the snapshot.

## Test/Build Signals
Local companions: CMP0086-OLD-build-check.cmake, CMP0086-OLD.cmake File snapshot: ^CMake Warning \(deprecated\) at CMP0086-OLD\.cmake:[0-9]+ \(cmake_policy\): The OLD behavior for policy CMP0086 will be removed from a future version of CMake\. The cmake-policies\(7\) manual explains that the OLD behaviors of all policies are deprecated and 
