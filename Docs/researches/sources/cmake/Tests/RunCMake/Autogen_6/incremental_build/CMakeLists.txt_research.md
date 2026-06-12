# Research: sources/cmake/Tests/RunCMake/Autogen_6/incremental_build/CMakeLists.txt

## Purpose

`CMakeLists.txt` defines a focused `RunCMake` scenario in the `RunCMake/Autogen_6` test family. It encodes the configure/build expectations, policy settings, and helper invocations needed to verify one edge case of CMake behavior over roughly 19 source lines.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `cmake_minimum_required()`, `project()`, `find_package()`, `set()`, `add_executable()`, `target_link_libraries()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/RunCMake/Autogen_6/incremental_build/main.cpp`.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `cmake_minimum_required()`, `project()`, `find_package()`, `set()`, `add_executable()`, `target_link_libraries()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

It participates in the `RunCMake` driver rooted at `sources/cmake/Tests/RunCMake/Autogen_6/RunCMakeTest.cmake`. The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/RunCMake/Autogen_6/incremental_build/main.cpp`. Its main concrete dependencies are the sibling fixture files it configures: `main.cpp`. External tool dependencies are CMake itself plus whatever platform/compiler SDKs the scenario intentionally probes.

## Integration Points

The file integrates into the `RunCMake/Autogen_6` test lane under `sources/cmake/Tests/RunCMake/Autogen_6/incremental_build`. It is wired into configuration by `sources/cmake/Tests/RunCMake/Autogen_6/incremental_build/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/Autogen_6/RunCMakeTest.cmake`.

## Risks

The main risk is false confidence in the scenario setup: small changes to policy defaults, platform variables, expected diagnostics, or helper-command ordering can make the test pass while no longer exercising the intended CMake edge case.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/Autogen_6/RunCMakeTest.cmake`. Relevant signals are configure-time success/failure, expected diagnostics, and whether the build graph or platform probe matches the scenario encoded by the test.
