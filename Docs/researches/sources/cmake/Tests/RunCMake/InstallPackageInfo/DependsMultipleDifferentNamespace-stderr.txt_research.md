# Research: sources/cmake/Tests/RunCMake/InstallPackageInfo/DependsMultipleDifferentNamespace-stderr.txt

## Purpose
This golden stderr file records the diagnostic stream expected from the paired RunCMake scenario. It fixes the failure or warning contract that the test harness compares against.

## Important APIs/Data Structures
Important structures are textual assertions rather than APIs. Representative lines include: `CMake Error in CMakeLists\.txt:; install\(EXPORT "bar" \.\.\.\) includes target "bar" which requires target "foo"; that is not in this export set, but in another export set which is exported; multiple times with different namespaces: cmake/foo\.cmake, cps/foo\.cps\.`.

## Control Flow
There is no executable control flow in the file itself. Its effective flow is upstream: a failing or warning scenario emits diagnostics, and the harness compares this file against actual stderr.

## Dependencies
Its primary dependency is the paired RunCMake scenario that produces comparable output.

## Integration Points
It integrates as a golden file for the `DependsMultipleDifferentNamespace` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden outputs are brittle when diagnostics, formatting, or toolchain wording changes.

## Test/Build Signals
Expected log snippets: `CMake Error in CMakeLists\.txt:; install\(EXPORT "bar" \.\.\.\) includes target "bar" which requires target "foo"; that is not in this export set, but in another export set which is exported`. File snapshot: CMake Error in CMakeLists\.txt: install\(EXPORT "bar" \.\.\.\) includes target "bar" which requires target "foo" that is not in this export set, but in another export set which is exported
