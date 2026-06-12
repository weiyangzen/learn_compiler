# Research: sources/cmake/Tests/RunCMake/AppleTextStubs/Library-import.cmake

## Purpose

`Library-import.cmake` defines a focused `RunCMake` scenario in the `RunCMake/AppleTextStubs` test family. It encodes the configure/build expectations, policy settings, and helper invocations needed to verify one edge case of CMake behavior over roughly 54 source lines.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `enable_language()`, `find_package()`, `add_executable()`, `target_link_libraries()`, `get_property()`, `if()`, `message()`, `endif()`, `include()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/RunCMake/AppleTextStubs/foo.c`, `sources/cmake/Tests/RunCMake/AppleTextStubs/main.c`. Important literal parameters include `foo-install::foo: ENABLE_EXPORTS not set.`, `foo-install::foo: IMPORTED_IMPLIB_RELEASE not set.`, `Release/libfoo.tbd$`, `foo-install::foo: ${implib}: wrong value for IMPORTED_IMPLIB_RELEASE.`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `enable_language()`, `find_package()`, `add_executable()`, `target_link_libraries()`, `get_property()`, `if()`, `message()`, `endif()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

It participates in the `RunCMake` driver rooted at `sources/cmake/Tests/RunCMake/AppleTextStubs/RunCMakeTest.cmake`. The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/RunCMake/AppleTextStubs/foo.c`, `sources/cmake/Tests/RunCMake/AppleTextStubs/main.c`. Its main concrete dependencies are the sibling fixture files it configures: `CMakeLists.txt`, `Framework-export.cmake`, `Framework-import.cmake`, `Framework-install-check.cmake`, `Framework.cmake`, `Library-export.cmake`, `LibraryWithOutputs-install-check.cmake`, `LibraryWithOutputs.cmake`. External tool dependencies are CMake itself plus whatever platform/compiler SDKs the scenario intentionally probes.

## Integration Points

The file integrates into the `RunCMake/AppleTextStubs` test lane under `sources/cmake/Tests/RunCMake/AppleTextStubs`. It is wired into configuration by `sources/cmake/Tests/RunCMake/AppleTextStubs/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/AppleTextStubs/RunCMakeTest.cmake`.

## Risks

The main risk is false confidence in the scenario setup: small changes to policy defaults, platform variables, expected diagnostics, or helper-command ordering can make the test pass while no longer exercising the intended CMake edge case.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/AppleTextStubs/RunCMakeTest.cmake`. Relevant signals are configure-time success/failure, expected diagnostics, and whether the build graph or platform probe matches the scenario encoded by the test.
