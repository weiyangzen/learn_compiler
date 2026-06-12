# Research: sources/cmake/Tests/RunCMake/AppleSDK/NoSDK.cmake

## Purpose

`NoSDK.cmake` defines a focused `RunCMake` scenario in the `RunCMake/AppleSDK` test family. It encodes the configure/build expectations, policy settings, and helper invocations needed to verify one edge case of CMake behavior over roughly 5 source lines.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `enable_language()`, `message()`. Important literal parameters include `CMAKE_C_COMPILER_APPLE_SYSROOT='${CMAKE_C_COMPILER_APPLE_SYSROOT}'`, `CMAKE_CXX_COMPILER_APPLE_SYSROOT='${CMAKE_CXX_COMPILER_APPLE_SYSROOT}'`, `CMAKE_OBJC_COMPILER_APPLE_SYSROOT='${CMAKE_OBJC_COMPILER_APPLE_SYSROOT}'`, `CMAKE_OBJCXX_COMPILER_APPLE_SYSROOT='${CMAKE_OBJCXX_COMPILER_APPLE_SYSROOT}'`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `enable_language()`, `message()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

It participates in the `RunCMake` driver rooted at `sources/cmake/Tests/RunCMake/AppleSDK/RunCMakeTest.cmake`. Its main concrete dependencies are the sibling fixture files it configures: `CMakeLists.txt`, `NoSDK-stdout.txt`, `RunCMakeTest.cmake`, `SDK-stdout.txt`, `SDK.cmake`. External tool dependencies are CMake itself plus whatever platform/compiler SDKs the scenario intentionally probes.

## Integration Points

The file integrates into the `RunCMake/AppleSDK` test lane under `sources/cmake/Tests/RunCMake/AppleSDK`. It is wired into configuration by `sources/cmake/Tests/RunCMake/AppleSDK/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/AppleSDK/RunCMakeTest.cmake`.

## Risks

The main risk is false confidence in the scenario setup: small changes to policy defaults, platform variables, expected diagnostics, or helper-command ordering can make the test pass while no longer exercising the intended CMake edge case.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/AppleSDK/RunCMakeTest.cmake`. Relevant signals are configure-time success/failure, expected diagnostics, and whether the build graph or platform probe matches the scenario encoded by the test.
