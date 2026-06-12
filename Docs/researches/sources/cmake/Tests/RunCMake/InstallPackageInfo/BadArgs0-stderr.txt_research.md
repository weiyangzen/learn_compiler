# Research: sources/cmake/Tests/RunCMake/InstallPackageInfo/BadArgs0-stderr.txt

## Purpose
This golden stderr file records the diagnostic stream expected from the paired RunCMake scenario. It fixes the failure or warning contract that the test harness compares against.

## Important APIs/Data Structures
Important structures are textual assertions rather than APIs. Representative lines include: `CMake Error at BadArgs0\.cmake:[0-9]+ \(install\):; install PACKAGE_INFO given invalid argument:; PACKAGE_INFO: missing required value; Call Stack \(most recent call first\):`.

## Control Flow
There is no executable control flow in the file itself. Its effective flow is upstream: a failing or warning scenario emits diagnostics, and the harness compares this file against actual stderr.

## Dependencies
Its primary dependency is the paired RunCMake scenario that produces comparable output.

## Integration Points
It integrates as a golden file for the `BadArgs0` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden outputs are brittle when diagnostics, formatting, or toolchain wording changes.

## Test/Build Signals
Expected log snippets: `CMake Error at BadArgs0\.cmake:[0-9]+ \(install\):; install PACKAGE_INFO given invalid argument:; PACKAGE_INFO: missing required value`. File snapshot: CMake Error at BadArgs0\.cmake:[0-9]+ \(install\): install PACKAGE_INFO given invalid argument: PACKAGE_INFO: missing required value
