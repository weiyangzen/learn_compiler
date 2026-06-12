# Research: sources/cmake/Tests/RunCMake/AutoExportDll/AutoExportShort.cmake

## Purpose

`AutoExportShort.cmake` defines a focused `RunCMake` scenario in the `RunCMake/AutoExportDll` test family. It encodes the configure/build expectations, policy settings, and helper invocations needed to verify one edge case of CMake behavior over roughly 29 source lines.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `set()`, `project()`, `add_subdirectory()`, `add_library()`, `set_property()`, `if()`, `endif()`, `add_executable()`, `set_target_properties()`, `target_link_libraries()`, `enable_language()`, `target_sources()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/RunCMake/AutoExportDll/cppCLI.cxx`, `sources/cmake/Tests/RunCMake/AutoExportDll/foo.c`, `sources/cmake/Tests/RunCMake/AutoExportDll/hello.cxx`, `sources/cmake/Tests/RunCMake/AutoExportDll/hello.h`, `sources/cmake/Tests/RunCMake/AutoExportDll/hello2.c`, `sources/cmake/Tests/RunCMake/AutoExportDll/nop.asm`. Important literal parameters include `ARM64`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `set()`, `project()`, `add_subdirectory()`, `add_library()`, `set_property()`, `if()`, `endif()`, `add_executable()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

It participates in the `RunCMake` driver rooted at `sources/cmake/Tests/RunCMake/AutoExportDll/RunCMakeTest.cmake`. The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/RunCMake/AutoExportDll/cppCLI.cxx`, `sources/cmake/Tests/RunCMake/AutoExportDll/foo.c`, `sources/cmake/Tests/RunCMake/AutoExportDll/hello.cxx`, `sources/cmake/Tests/RunCMake/AutoExportDll/hello.h`, `sources/cmake/Tests/RunCMake/AutoExportDll/hello2.c`, `sources/cmake/Tests/RunCMake/AutoExportDll/nop.asm`, `sources/cmake/Tests/RunCMake/AutoExportDll/objlib.c`, `sources/cmake/Tests/RunCMake/AutoExportDll/say.cxx`. Its main concrete dependencies are the sibling fixture files it configures: `AIXExportExplicit-build-result.txt`, `AIXExportExplicit-build-stdout.txt`, `AIXExportExplicit.cmake`, `AIXExportExplicitLib.c`, `AIXExportExplicitMain.c`, `AutoExport.cmake`, `AutoExportBuild-stderr.txt`, `AutoExportShortBuild-stderr.txt`. External tool dependencies are CMake itself plus whatever platform/compiler SDKs the scenario intentionally probes.

## Integration Points

The file integrates into the `RunCMake/AutoExportDll` test lane under `sources/cmake/Tests/RunCMake/AutoExportDll`. It is wired into configuration by `sources/cmake/Tests/RunCMake/AutoExportDll/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/AutoExportDll/RunCMakeTest.cmake`.

## Risks

The main risk is false confidence in the scenario setup: small changes to policy defaults, platform variables, expected diagnostics, or helper-command ordering can make the test pass while no longer exercising the intended CMake edge case.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/AutoExportDll/RunCMakeTest.cmake`. Relevant signals are configure-time success/failure, expected diagnostics, and whether the build graph or platform probe matches the scenario encoded by the test.
