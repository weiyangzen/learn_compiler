# Research: sources/cmake/Tests/RunCMake/AppleTextStubs/RunCMakeTest.cmake

## Purpose

`RunCMakeTest.cmake` defines a focused `RunCMake` scenario in the `RunCMake/AppleTextStubs` test family. It encodes the configure/build expectations, policy settings, and helper invocations needed to verify one edge case of CMake behavior over roughly 63 source lines.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `include()`, `function()`, `if()`, `set()`, `endif()`, `run_cmake()`, `run_cmake_command()`, `cmake_language()`, `else()`, `endfunction()`, `build_project()`, `unset()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/RunCMake/AppleTextStubs/Framework.cmake`, `sources/cmake/Tests/RunCMake/AppleTextStubs/LibraryWithOutputs.cmake`, `sources/cmake/Tests/RunCMake/AppleTextStubs/LibraryWithVersions.cmake`, `sources/cmake/Tests/RunCMake/AppleTextStubs/Simple.cmake`, `sources/cmake/Tests/RunCMake/AppleTextStubs/foo.c`. Important literal parameters include `${ARGC}`, `1`, `${RunCMake_BINARY_DIR}/${test}-export-build`, `/Release`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `include()`, `function()`, `if()`, `set()`, `endif()`, `run_cmake()`, `run_cmake_command()`, `cmake_language()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/RunCMake/AppleTextStubs/Framework.cmake`, `sources/cmake/Tests/RunCMake/AppleTextStubs/LibraryWithOutputs.cmake`, `sources/cmake/Tests/RunCMake/AppleTextStubs/LibraryWithVersions.cmake`, `sources/cmake/Tests/RunCMake/AppleTextStubs/Simple.cmake`, `sources/cmake/Tests/RunCMake/AppleTextStubs/foo.c`. Its main concrete dependencies are the sibling fixture files it configures: `CMakeLists.txt`, `Framework-export.cmake`, `Framework-import.cmake`, `Framework-install-check.cmake`, `Framework.cmake`, `Library-export.cmake`, `Library-import.cmake`, `LibraryWithOutputs-install-check.cmake`. External tool dependencies are CMake itself plus whatever platform/compiler SDKs the scenario intentionally probes.

## Integration Points

The file integrates into the `RunCMake/AppleTextStubs` test lane under `sources/cmake/Tests/RunCMake/AppleTextStubs`. It is wired into configuration by `sources/cmake/Tests/RunCMake/AppleTextStubs/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/AppleTextStubs/RunCMakeTest.cmake`.

## Risks

The main risk is false confidence in the scenario setup: small changes to policy defaults, platform variables, expected diagnostics, or helper-command ordering can make the test pass while no longer exercising the intended CMake edge case.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/AppleTextStubs/RunCMakeTest.cmake`. Relevant signals are configure-time success/failure, expected diagnostics, and whether the build graph or platform probe matches the scenario encoded by the test.
