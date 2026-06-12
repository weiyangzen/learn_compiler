# Research: sources/cmake/Tests/RunCMake/Autogen_7/RunCMakeTest.cmake

## Purpose

`RunCMakeTest.cmake` defines a focused `RunCMake` scenario in the `RunCMake/Autogen_7` test family. It encodes the configure/build expectations, policy settings, and helper invocations needed to verify one edge case of CMake behavior over roughly 13 source lines.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `include()`, `if()`, `set()`, `run_cmake()`, `endif()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/RunCMake/Autogen_7/AutoMocIncludeDirectories.cmake`, `sources/cmake/Tests/RunCMake/Autogen_7/AutoMocIncludeDirectoriesShort.cmake`. Important literal parameters include `-DQt${with_qt_version}_DIR:PATH=${Qt${with_qt_version}_DIR}`, `-DCMAKE_PREFIX_PATH:STRING=${CMAKE_PREFIX_PATH}`, `(Ninja|Makefiles|Visual Studio)`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `include()`, `if()`, `set()`, `run_cmake()`, `endif()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/RunCMake/Autogen_7/AutoMocIncludeDirectories.cmake`, `sources/cmake/Tests/RunCMake/Autogen_7/AutoMocIncludeDirectoriesShort.cmake`. Its main concrete dependencies are the sibling fixture files it configures: `AutoMocIncludeDirectories-check.cmake`, `AutoMocIncludeDirectories.cmake`, `AutoMocIncludeDirectoriesShort-check.cmake`, `AutoMocIncludeDirectoriesShort.cmake`, `CMakeLists.txt`. External tool dependencies are CMake itself plus whatever platform/compiler SDKs the scenario intentionally probes.

## Integration Points

The file integrates into the `RunCMake/Autogen_7` test lane under `sources/cmake/Tests/RunCMake/Autogen_7`. It is wired into configuration by `sources/cmake/Tests/RunCMake/Autogen_7/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/Autogen_7/RunCMakeTest.cmake`.

## Risks

The main risk is false confidence in the scenario setup: small changes to policy defaults, platform variables, expected diagnostics, or helper-command ordering can make the test pass while no longer exercising the intended CMake edge case.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/Autogen_7/RunCMakeTest.cmake`. Relevant signals are configure-time success/failure, expected diagnostics, and whether the build graph or platform probe matches the scenario encoded by the test.
