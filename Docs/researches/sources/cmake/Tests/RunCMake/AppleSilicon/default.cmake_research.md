# Research: sources/cmake/Tests/RunCMake/AppleSilicon/default.cmake

## Purpose

`default.cmake` defines a focused `RunCMake` scenario in the `RunCMake/AppleSilicon` test family. It encodes the configure/build expectations, policy settings, and helper invocations needed to verify one edge case of CMake behavior over roughly 15 source lines.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `enable_language()`, `if()`, `set()`, `elseif()`, `else()`, `message()`, `endif()`, `add_library()`, `target_compile_definitions()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/RunCMake/AppleSilicon/arm64.c`, `sources/cmake/Tests/RunCMake/AppleSilicon/default.c`, `sources/cmake/Tests/RunCMake/AppleSilicon/x86_64.c`. Important literal parameters include `arm64`, `x86_64`, `CMAKE_OSX_ARCHITECTURES is '${CMAKE_OSX_ARCHITECTURES}', not empty ''`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `enable_language()`, `if()`, `set()`, `elseif()`, `else()`, `message()`, `endif()`, `add_library()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

It participates in the `RunCMake` driver rooted at `sources/cmake/Tests/RunCMake/AppleSilicon/RunCMakeTest.cmake`. The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/RunCMake/AppleSilicon/arm64.c`, `sources/cmake/Tests/RunCMake/AppleSilicon/default.c`, `sources/cmake/Tests/RunCMake/AppleSilicon/x86_64.c`. Its main concrete dependencies are the sibling fixture files it configures: `CMakeLists.txt`, `RunCMakeTest.cmake`, `arm64-common.cmake`, `arm64-env.cmake`, `arm64-var.cmake`, `arm64.c`, `default-target-arm64-build-check.cmake`, `default-target-arm64.cmake`. External tool dependencies are CMake itself plus whatever platform/compiler SDKs the scenario intentionally probes.

## Integration Points

The file integrates into the `RunCMake/AppleSilicon` test lane under `sources/cmake/Tests/RunCMake/AppleSilicon`. It is wired into configuration by `sources/cmake/Tests/RunCMake/AppleSilicon/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/AppleSilicon/RunCMakeTest.cmake`.

## Risks

The main risk is false confidence in the scenario setup: small changes to policy defaults, platform variables, expected diagnostics, or helper-command ordering can make the test pass while no longer exercising the intended CMake edge case.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/AppleSilicon/RunCMakeTest.cmake`. Relevant signals are configure-time success/failure, expected diagnostics, and whether the build graph or platform probe matches the scenario encoded by the test.
