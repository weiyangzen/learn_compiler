# Research: sources/cmake/Tests/RunCMake/AutoExportDll/RunCMakeTest.cmake

## Purpose

`RunCMakeTest.cmake` defines a focused `RunCMake` scenario in the `RunCMake/AutoExportDll` test family. It encodes the configure/build expectations, policy settings, and helper invocations needed to verify one edge case of CMake behavior over roughly 78 source lines.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `include()`, `set()`, `function()`, `file()`, `run_cmake()`, `unset()`, `if()`, `return()`, `endif()`, `run_cmake_command()`, `message()`, `else()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/RunCMake/AutoExportDll/AIXExportExplicit.cmake`, `sources/cmake/Tests/RunCMake/AutoExportDll/AutoExport.cmake`, `sources/cmake/Tests/RunCMake/AutoExportDll/AutoExportShort.cmake`, `sources/cmake/Tests/RunCMake/AutoExportDll/say.cxx`. Important literal parameters include `${RunCMake_BINARY_DIR}/${name}-build`, `${RunCMake_TEST_BINARY_DIR}`, `Watcom WMake|Borland Makefiles|FASTBuild`, `OrangeC`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `include()`, `set()`, `function()`, `file()`, `run_cmake()`, `unset()`, `if()`, `return()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/RunCMake/AutoExportDll/AIXExportExplicit.cmake`, `sources/cmake/Tests/RunCMake/AutoExportDll/AutoExport.cmake`, `sources/cmake/Tests/RunCMake/AutoExportDll/AutoExportShort.cmake`, `sources/cmake/Tests/RunCMake/AutoExportDll/say.cxx`. Its main concrete dependencies are the sibling fixture files it configures: `AIXExportExplicit-build-result.txt`, `AIXExportExplicit-build-stdout.txt`, `AIXExportExplicit.cmake`, `AIXExportExplicitLib.c`, `AIXExportExplicitMain.c`, `AutoExport.cmake`, `AutoExportBuild-stderr.txt`, `AutoExportShort.cmake`. External tool dependencies are CMake itself plus whatever platform/compiler SDKs the scenario intentionally probes.

## Integration Points

The file integrates into the `RunCMake/AutoExportDll` test lane under `sources/cmake/Tests/RunCMake/AutoExportDll`. It is wired into configuration by `sources/cmake/Tests/RunCMake/AutoExportDll/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/AutoExportDll/RunCMakeTest.cmake`.

## Risks

The main risk is false confidence in the scenario setup: small changes to policy defaults, platform variables, expected diagnostics, or helper-command ordering can make the test pass while no longer exercising the intended CMake edge case.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/AutoExportDll/RunCMakeTest.cmake`. Relevant signals are configure-time success/failure, expected diagnostics, and whether the build graph or platform probe matches the scenario encoded by the test.
