# Research: sources/cmake/Tests/RunCMake/ARCHIVER-prefix/RunCMakeTest.cmake

## Purpose

`RunCMakeTest.cmake` defines a focused `RunCMake` scenario in the `RunCMake/ARCHIVER-prefix` test family. It encodes the configure/build expectations, policy settings, and helper invocations needed to verify one edge case of CMake behavior over roughly 30 source lines.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `include()`, `macro()`, `set()`, `run_cmake_command()`, `unset()`, `endmacro()`, `run_cmake()`, `if()`, `endif()`, `run_cmake_target()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/ARCHIVER_expansion.cmake`, `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/bad_SHELL_usage.cmake`. Important literal parameters include `Ninja|Makefile|Xcode|Visual Studio`, `Xcode|Visual Studio`, `Intel`, `.*`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `include()`, `macro()`, `set()`, `run_cmake_command()`, `unset()`, `endmacro()`, `run_cmake()`, `if()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/ARCHIVER_expansion.cmake`, `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/bad_SHELL_usage.cmake`. Its main concrete dependencies are the sibling fixture files it configures: `ARCHIVER_expansion-ARCHIVER-check.cmake`, `ARCHIVER_expansion-ARCHIVER_NESTED-check.cmake`, `ARCHIVER_expansion-ARCHIVER_NESTED_SHELL-check.cmake`, `ARCHIVER_expansion-ARCHIVER_SHELL-check.cmake`, `ARCHIVER_expansion-validation.cmake`, `ARCHIVER_expansion.cmake`, `CMakeLists.txt`, `bad_SHELL_usage-result.txt`. External tool dependencies are CMake itself plus whatever platform/compiler SDKs the scenario intentionally probes.

## Integration Points

The file integrates into the `RunCMake/ARCHIVER-prefix` test lane under `sources/cmake/Tests/RunCMake/ARCHIVER-prefix`. It is wired into configuration by `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/RunCMakeTest.cmake`.

## Risks

The main risk is false confidence in the scenario setup: small changes to policy defaults, platform variables, expected diagnostics, or helper-command ordering can make the test pass while no longer exercising the intended CMake edge case.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/RunCMakeTest.cmake`. Relevant signals are configure-time success/failure, expected diagnostics, and whether the build graph or platform probe matches the scenario encoded by the test.
