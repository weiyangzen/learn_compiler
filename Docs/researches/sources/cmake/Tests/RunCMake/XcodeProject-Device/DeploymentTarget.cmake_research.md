# Research: sources/cmake/Tests/RunCMake/XcodeProject-Device/DeploymentTarget.cmake

## Purpose
Scenario that verifies CMake emits the correct Apple deployment target settings into an Xcode framework build for multiple device platforms.

## Important APIs/Data Structures
Uses `enable_language(C)`, conditional `set(CMAKE_OSX_DEPLOYMENT_TARGET ...)`, several `CMAKE_XCODE_ATTRIBUTE_*` assignments, `add_library`, and `set_target_properties(... FRAMEWORK TRUE)`.

## Control Flow
The script branches on `CMAKE_SYSTEM_NAME`, assigns an expected minimum deployment target and signing/bitcode settings per platform, then builds a static framework from `DeploymentTarget.c`.

## Dependencies
Depends on Xcode generator support, Apple SDK identifiers such as `iOS`, `visionOS`, `watchOS`, and `tvOS`, plus the compile-time assertions in `DeploymentTarget.c`.

## Integration Points
Paired directly with `DeploymentTarget.c`, whose preprocessor checks validate that the chosen deployment target propagated into compilation.

## Risks
Tightly coupled to Apple SDK macro names and the deployment-target defaults expected by the test. New SDK versions can require updates.

## Test/Build Signals
Successful compilation of `DeploymentTarget.c` proves the platform-specific deployment macro matched the value set here.
