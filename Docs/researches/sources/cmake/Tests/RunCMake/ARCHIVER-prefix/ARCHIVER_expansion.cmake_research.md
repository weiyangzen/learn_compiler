# Research: sources/cmake/Tests/RunCMake/ARCHIVER-prefix/ARCHIVER_expansion.cmake

## Purpose

`ARCHIVER_expansion.cmake` defines a focused `RunCMake` scenario in the `RunCMake/ARCHIVER-prefix` test family. It encodes the configure/build expectations, policy settings, and helper invocations needed to verify one edge case of CMake behavior over roughly 66 source lines.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `enable_language()`, `set()`, `get_property()`, `if()`, `endif()`, `add_executable()`, `function()`, `add_library()`, `set_property()`, `add_dependencies()`, `endfunction()`, `add_test_library()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/dump.c`, `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/lib.c`. Important literal parameters include `${CMAKE_CURRENT_BINARY_DIR}${cfg_dir}/dump${CMAKE_EXECUTABLE_SUFFIX}`, `\`, `create_archive <LINK_FLAGS>`, `${options}`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `enable_language()`, `set()`, `get_property()`, `if()`, `endif()`, `add_executable()`, `function()`, `add_library()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

It participates in the `RunCMake` driver rooted at `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/RunCMakeTest.cmake`. The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/dump.c`, `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/lib.c`. Its main concrete dependencies are the sibling fixture files it configures: `ARCHIVER_expansion-ARCHIVER-check.cmake`, `ARCHIVER_expansion-ARCHIVER_NESTED-check.cmake`, `ARCHIVER_expansion-ARCHIVER_NESTED_SHELL-check.cmake`, `ARCHIVER_expansion-ARCHIVER_SHELL-check.cmake`, `ARCHIVER_expansion-validation.cmake`, `CMakeLists.txt`, `RunCMakeTest.cmake`, `bad_SHELL_usage-result.txt`. External tool dependencies are CMake itself plus whatever platform/compiler SDKs the scenario intentionally probes.

## Integration Points

The file integrates into the `RunCMake/ARCHIVER-prefix` test lane under `sources/cmake/Tests/RunCMake/ARCHIVER-prefix`. It is wired into configuration by `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/RunCMakeTest.cmake`.

## Risks

The main risk is false confidence in the scenario setup: small changes to policy defaults, platform variables, expected diagnostics, or helper-command ordering can make the test pass while no longer exercising the intended CMake edge case.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/ARCHIVER-prefix/RunCMakeTest.cmake`. Relevant signals are configure-time success/failure, expected diagnostics, and whether the build graph or platform probe matches the scenario encoded by the test.
