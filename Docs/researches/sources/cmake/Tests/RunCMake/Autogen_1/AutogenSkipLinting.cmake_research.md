# Research: sources/cmake/Tests/RunCMake/Autogen_1/AutogenSkipLinting.cmake

## Purpose

`AutogenSkipLinting.cmake` defines a focused `RunCMake` scenario in the `RunCMake/Autogen_1` test family. It encodes the configure/build expectations, policy settings, and helper invocations needed to verify one edge case of CMake behavior over roughly 16 source lines.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `enable_language()`, `find_package()`, `set()`, `add_executable()`, `set_source_files_properties()`, `target_link_libraries()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/RunCMake/Autogen_1/SkipLinting.cxx`, `sources/cmake/Tests/RunCMake/Autogen_1/SkipLinting.h`. Important literal parameters include `$<1:${PSEUDO_IWYU}>`, `$<1:${PSEUDO_TIDY}>`, `$<1:${PSEUDO_CPPLINT}>`, `$<1:${PSEUDO_CPPCHECK}>`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `enable_language()`, `find_package()`, `set()`, `add_executable()`, `set_source_files_properties()`, `target_link_libraries()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

It participates in the `RunCMake` driver rooted at `sources/cmake/Tests/RunCMake/Autogen_1/RunCMakeTest.cmake`. The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/RunCMake/Autogen_1/SkipLinting.cxx`, `sources/cmake/Tests/RunCMake/Autogen_1/SkipLinting.h`. Its main concrete dependencies are the sibling fixture files it configures: `AutogenDuplicateDependency.cmake`, `AutogenSkipLinting-build-stderr.txt`, `AutogenUseSystemIncludeCommon.cmake`, `AutogenUseSystemIncludeOff.cmake`, `AutogenUseSystemIncludeOn.cmake`, `AutogenUseSystemIncludeShortCommon.cmake`, `AutogenUseSystemIncludeShortOff.cmake`, `AutogenUseSystemIncludeShortOn.cmake`. External tool dependencies are CMake itself plus whatever platform/compiler SDKs the scenario intentionally probes.

## Integration Points

The file integrates into the `RunCMake/Autogen_1` test lane under `sources/cmake/Tests/RunCMake/Autogen_1`. It is wired into configuration by `sources/cmake/Tests/RunCMake/Autogen_1/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/Autogen_1/RunCMakeTest.cmake`.

## Risks

The main risk is false confidence in the scenario setup: small changes to policy defaults, platform variables, expected diagnostics, or helper-command ordering can make the test pass while no longer exercising the intended CMake edge case.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/Autogen_1/RunCMakeTest.cmake`. Relevant signals are configure-time success/failure, expected diagnostics, and whether the build graph or platform probe matches the scenario encoded by the test.
