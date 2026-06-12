# Research: sources/cmake/Tests/RunCMake/InstallExportsAsPackageInfo/MissingPackageName-stderr.txt

## Purpose
This golden stderr file records the diagnostic stream expected from the paired RunCMake scenario. It fixes the failure or warning contract that the test harness compares against.

## Important APIs/Data Structures
Important structures are textual assertions rather than APIs. Representative lines include: `CMake Error at MissingPackageName.cmake:2 \(install\):; install CMAKE_INSTALL_EXPORTS_AS_PACKAGE_INFO missing package name for; export "foo"\.; Call Stack \(most recent call first\):`.

## Control Flow
There is no executable control flow in the file itself. Its effective flow is upstream: a failing or warning scenario emits diagnostics, and the harness compares this file against actual stderr.

## Dependencies
The artifact depends on the paired scenario and any named companion files such as `MissingPackageName.cmake`. Its primary external dependency is the RunCMake comparison harness.

## Integration Points
It integrates as a golden file for the `MissingPackageName` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden outputs are brittle when diagnostics, formatting, or toolchain wording changes.

## Test/Build Signals
Expected log snippets: `CMake Error at MissingPackageName.cmake:2 \(install\):; install CMAKE_INSTALL_EXPORTS_AS_PACKAGE_INFO missing package name for; export "foo"\.`. Companion artifacts mentioned in-file: `MissingPackageName.cmake`. File snapshot: CMake Error at MissingPackageName.cmake:2 \(install\): install CMAKE_INSTALL_EXPORTS_AS_PACKAGE_INFO missing package name for export "foo"\.
