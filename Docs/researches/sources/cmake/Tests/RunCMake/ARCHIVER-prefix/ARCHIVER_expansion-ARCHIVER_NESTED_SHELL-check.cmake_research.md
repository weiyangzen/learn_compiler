# Research: sources/cmake/Tests/RunCMake/ARCHIVER-prefix/ARCHIVER_expansion-ARCHIVER_NESTED_SHELL-check.cmake

## Purpose

`ARCHIVER_expansion-ARCHIVER_NESTED_SHELL-check.cmake` defines a focused `RunCMake` scenario in the `RunCMake/ARCHIVER-prefix` test family. It encodes the configure/build expectations, policy settings, and helper invocations needed to verify one edge case of CMake behavior over roughly 4 source lines.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `set()`, `include()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/ARCHIVER_expansion-validation.cmake`, `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/ARCHIVER_expansion.cmake`. Important literal parameters include `ARCHIVER_NESTED_SHELL.txt`, `${CMAKE_CURRENT_LIST_DIR}/ARCHIVER_expansion-validation.cmake`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `set()`, `include()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

It participates in the `RunCMake` driver rooted at `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/RunCMakeTest.cmake`. The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/ARCHIVER_expansion-validation.cmake`, `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/ARCHIVER_expansion.cmake`. Its main concrete dependencies are the sibling fixture files it configures: `ARCHIVER_expansion-ARCHIVER-check.cmake`, `ARCHIVER_expansion-ARCHIVER_NESTED-check.cmake`, `ARCHIVER_expansion-ARCHIVER_SHELL-check.cmake`, `ARCHIVER_expansion-validation.cmake`, `ARCHIVER_expansion.cmake`, `CMakeLists.txt`, `RunCMakeTest.cmake`, `bad_SHELL_usage-result.txt`. External tool dependencies are CMake itself plus whatever platform/compiler SDKs the scenario intentionally probes.

## Integration Points

The file integrates into the `RunCMake/ARCHIVER-prefix` test lane under `sources/cmake/Tests/RunCMake/ARCHIVER-prefix`. It is wired into configuration by `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/RunCMakeTest.cmake`.

## Risks

The main risk is false confidence in the scenario setup: small changes to policy defaults, platform variables, expected diagnostics, or helper-command ordering can make the test pass while no longer exercising the intended CMake edge case.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/RunCMakeTest.cmake`. Relevant signals are configure-time success/failure, expected diagnostics, and whether the build graph or platform probe matches the scenario encoded by the test.
