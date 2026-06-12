# Research: sources/cmake/Tests/RunCMake/UseSWIG/CMP0078-WARN-stderr.txt

## Purpose
This file is a golden expected stderr snapshot for the `CMP0078-WARN-stderr` case in `UseSWIG` and anchors output-sensitive regression checks.

## Important APIs/Data Structures
No callable APIs are defined; the artifact is line-oriented reference data. Key tokens present: CMP0078, WARN.

## Control Flow
There is no executable control flow in the artifact itself; the harness compares this snapshot against actual command output, generated file content, or exit-state results.

## Dependencies
Sibling case artifacts: CMP0078-WARN-stdout.txt, CMP0078-WARN.cmake Nearest harness: `sources/cmake/Tests/RunCMake/UseSWIG/RunCMakeTest.cmake`

## Integration Points
It serves as oracle data for sibling `*-check.cmake` scripts or the RunCMake result matcher, tying the case to exact diagnostics or return codes.

## Risks
The main risk is expectation drift: diagnostic wording, path formatting, generator-specific noise, or exit statuses can change across toolchain updates and invalidate the snapshot.

## Test/Build Signals
Local companions: CMP0078-WARN-stdout.txt, CMP0078-WARN.cmake File snapshot: CMake Warning \(policy\) at .*/Modules/UseSWIG\.cmake:[0-9]+ \(cmake_policy\): Policy CMP0078 is not set: UseSWIG generates standard target names\. Run "cmake --help-policy CMP0078" for policy details\. Use the cmake_policy command to set the policy and suppre
