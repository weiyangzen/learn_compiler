# Research: sources/cmake/Tests/RunCMake/IntermediateDirStrategy/Collides-stderr.txt

## Purpose
This golden stderr file records the diagnostic stream expected from the paired RunCMake scenario. It fixes the failure or warning contract that the test harness compares against.

## Important APIs/Data Structures
Important structures are textual assertions rather than APIs. Representative lines include: `CMake Warning in collides/CMakeLists.txt:; The 'CubeTestPluginLogic' and 'TeamworkServerBlobStoreUploadSessionStore'; targets share an intermediate directory; .*/Tests/RunCMake/IntermediateDirStrategy/Collides-build/(collides/)?.o/039c43fd`.

## Control Flow
There is no executable control flow in the file itself. Its effective flow is upstream: a failing or warning scenario emits diagnostics, and the harness compares this file against actual stderr.

## Dependencies
The artifact depends on the paired scenario and any named companion files such as `collides/CMakeLists.txt`. Its primary external dependency is the RunCMake comparison harness.

## Integration Points
It integrates as a golden file for the `Collides` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden outputs are brittle when diagnostics, formatting, or toolchain wording changes.

## Test/Build Signals
Expected log snippets: `CMake Warning in collides/CMakeLists.txt:; The 'CubeTestPluginLogic' and 'TeamworkServerBlobStoreUploadSessionStore'; targets share an intermediate directory`. Companion artifacts mentioned in-file: `collides/CMakeLists.txt`. File snapshot: CMake Warning in collides/CMakeLists.txt: The 'CubeTestPluginLogic' and 'TeamworkServerBlobStoreUploadSessionStore' targets share an intermediate directory
