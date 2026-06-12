# Research: sources/cmake/Tests/RunCMake/AndroidTestUtilities/RunCMakeTest.cmake

## Purpose

`RunCMakeTest.cmake` defines a focused `RunCMake` scenario in the `RunCMake/AndroidTestUtilities` test family. It encodes the configure/build expectations, policy settings, and helper invocations needed to verify one edge case of CMake behavior over roughly 21 source lines.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `include()`, `function()`, `set()`, `file()`, `if()`, `else()`, `endif()`, `run_cmake()`, `run_cmake_command()`, `endfunction()`, `run_ATU()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/RunCMake/AndroidTestUtilities/SetupTest1.cmake`, `sources/cmake/Tests/RunCMake/AndroidTestUtilities/SetupTest2.cmake`, `sources/cmake/Tests/RunCMake/AndroidTestUtilities/SetupTest3.cmake`, `sources/cmake/Tests/RunCMake/AndroidTestUtilities/SetupTest4.cmake`. Important literal parameters include `${RunCMake_TEST_BINARY_DIR}`, `tests`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `include()`, `function()`, `set()`, `file()`, `if()`, `else()`, `endif()`, `run_cmake()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/RunCMake/AndroidTestUtilities/SetupTest1.cmake`, `sources/cmake/Tests/RunCMake/AndroidTestUtilities/SetupTest2.cmake`, `sources/cmake/Tests/RunCMake/AndroidTestUtilities/SetupTest3.cmake`, `sources/cmake/Tests/RunCMake/AndroidTestUtilities/SetupTest4.cmake`. Its main concrete dependencies are the sibling fixture files it configures: `CMakeLists.txt`, `SetupTest1.cmake`, `SetupTest1Build-check.cmake`, `SetupTest2.cmake`, `SetupTest2Build-check.cmake`, `SetupTest3.cmake`, `SetupTest3Build-check.cmake`, `SetupTest4.cmake`. External tool dependencies are CMake itself plus whatever platform/compiler SDKs the scenario intentionally probes.

## Integration Points

The file integrates into the `RunCMake/AndroidTestUtilities` test lane under `sources/cmake/Tests/RunCMake/AndroidTestUtilities`. It is wired into configuration by `sources/cmake/Tests/RunCMake/AndroidTestUtilities/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/AndroidTestUtilities/RunCMakeTest.cmake`.

## Risks

The main risk is false confidence in the scenario setup: small changes to policy defaults, platform variables, expected diagnostics, or helper-command ordering can make the test pass while no longer exercising the intended CMake edge case.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/AndroidTestUtilities/RunCMakeTest.cmake`. Relevant signals are configure-time success/failure, expected diagnostics, and whether the build graph or platform probe matches the scenario encoded by the test.
