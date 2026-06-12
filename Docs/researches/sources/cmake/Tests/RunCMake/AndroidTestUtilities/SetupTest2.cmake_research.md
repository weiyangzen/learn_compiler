# Research: sources/cmake/Tests/RunCMake/AndroidTestUtilities/SetupTest2.cmake

## Purpose

`SetupTest2.cmake` defines a focused `RunCMake` scenario in the `RunCMake/AndroidTestUtilities` test family. It encodes the configure/build expectations, policy settings, and helper invocations needed to verify one edge case of CMake behavior over roughly 30 source lines.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `enable_testing()`, `include()`, `add_custom_target()`, `find_program()`, `set()`, `android_add_test_data()`, `set_property()`, `add_dependencies()`. Important literal parameters include `https://data.kitware.com/api/v1/file/hashsum/%(algo)/%(hash)/download`, `data/a.txt`, `data/subfolder/b.txt`, `data/subfolder/protobuffer.p`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `enable_testing()`, `include()`, `add_custom_target()`, `find_program()`, `set()`, `android_add_test_data()`, `set_property()`, `add_dependencies()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

It participates in the `RunCMake` driver rooted at `sources/cmake/Tests/RunCMake/AndroidTestUtilities/RunCMakeTest.cmake`. Its main concrete dependencies are the sibling fixture files it configures: `CMakeLists.txt`, `RunCMakeTest.cmake`, `SetupTest1.cmake`, `SetupTest1Build-check.cmake`, `SetupTest2Build-check.cmake`, `SetupTest3.cmake`, `SetupTest3Build-check.cmake`, `SetupTest4.cmake`. External tool dependencies are CMake itself plus whatever platform/compiler SDKs the scenario intentionally probes.

## Integration Points

The file integrates into the `RunCMake/AndroidTestUtilities` test lane under `sources/cmake/Tests/RunCMake/AndroidTestUtilities`. It is wired into configuration by `sources/cmake/Tests/RunCMake/AndroidTestUtilities/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/AndroidTestUtilities/RunCMakeTest.cmake`.

## Risks

The main risk is false confidence in the scenario setup: small changes to policy defaults, platform variables, expected diagnostics, or helper-command ordering can make the test pass while no longer exercising the intended CMake edge case.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/AndroidTestUtilities/RunCMakeTest.cmake`. Relevant signals are configure-time success/failure, expected diagnostics, and whether the build graph or platform probe matches the scenario encoded by the test.
