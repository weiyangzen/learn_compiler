# Research: sources/cmake/Tests/RunCMake/Autogen_1/RunCMakeTest.cmake

## Purpose

`RunCMakeTest.cmake` defines a focused `RunCMake` scenario in the `RunCMake/Autogen_1` test family. It encodes the configure/build expectations, policy settings, and helper invocations needed to verify one edge case of CMake behavior over roughly 197 source lines.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `include()`, `run_cmake()`, `if()`, `set()`, `block()`, `run_cmake_command()`, `endblock()`, `foreach()`, `string()`, `else()`, `endif()`, `run_cmake_with_options()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/RunCMake/Autogen_1/AutogenDuplicateDependency.cmake`, `sources/cmake/Tests/RunCMake/Autogen_1/AutogenSkipLinting.cmake`, `sources/cmake/Tests/RunCMake/Autogen_1/AutogenUseSystemIncludeOff.cmake`, `sources/cmake/Tests/RunCMake/Autogen_1/AutogenUseSystemIncludeOn.cmake`, `sources/cmake/Tests/RunCMake/Autogen_1/AutogenUseSystemIncludeShortOff.cmake`, `sources/cmake/Tests/RunCMake/Autogen_1/AutogenUseSystemIncludeShortOn.cmake`. Important literal parameters include `-DQt${with_qt_version}_DIR:PATH=${Qt${with_qt_version}_DIR}`, `-DCMAKE_PREFIX_PATH:STRING=${CMAKE_PREFIX_PATH}`, `${RunCMake_BINARY_DIR}/Inspect-build/info.cmake`, `-AUTO${autogen_type}=ON`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `include()`, `run_cmake()`, `if()`, `set()`, `block()`, `run_cmake_command()`, `endblock()`, `foreach()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/RunCMake/Autogen_1/AutogenDuplicateDependency.cmake`, `sources/cmake/Tests/RunCMake/Autogen_1/AutogenSkipLinting.cmake`, `sources/cmake/Tests/RunCMake/Autogen_1/AutogenUseSystemIncludeOff.cmake`, `sources/cmake/Tests/RunCMake/Autogen_1/AutogenUseSystemIncludeOn.cmake`, `sources/cmake/Tests/RunCMake/Autogen_1/AutogenUseSystemIncludeShortOff.cmake`, `sources/cmake/Tests/RunCMake/Autogen_1/AutogenUseSystemIncludeShortOn.cmake`, `sources/cmake/Tests/RunCMake/Autogen_1/CMP0111-imported-target-full.cmake`, `sources/cmake/Tests/RunCMake/Autogen_1/CMP0111-imported-target-implib-only.cmake`. Its main concrete dependencies are the sibling fixture files it configures: `AutogenDuplicateDependency.cmake`, `AutogenSkipLinting-build-stderr.txt`, `AutogenSkipLinting.cmake`, `AutogenUseSystemIncludeCommon.cmake`, `AutogenUseSystemIncludeOff.cmake`, `AutogenUseSystemIncludeOn.cmake`, `AutogenUseSystemIncludeShortCommon.cmake`, `AutogenUseSystemIncludeShortOff.cmake`. External tool dependencies are CMake itself plus whatever platform/compiler SDKs the scenario intentionally probes.

## Integration Points

The file integrates into the `RunCMake/Autogen_1` test lane under `sources/cmake/Tests/RunCMake/Autogen_1`. It is wired into configuration by `sources/cmake/Tests/RunCMake/Autogen_1/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/Autogen_1/RunCMakeTest.cmake`.

## Risks

The main risk is false confidence in the scenario setup: small changes to policy defaults, platform variables, expected diagnostics, or helper-command ordering can make the test pass while no longer exercising the intended CMake edge case.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/Autogen_1/RunCMakeTest.cmake`. Relevant signals are configure-time success/failure, expected diagnostics, and whether the build graph or platform probe matches the scenario encoded by the test.
