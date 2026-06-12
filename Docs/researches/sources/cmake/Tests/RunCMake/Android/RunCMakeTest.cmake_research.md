# Research: sources/cmake/Tests/RunCMake/Android/RunCMakeTest.cmake

## Purpose

`RunCMakeTest.cmake` defines a focused `RunCMake` scenario in the `RunCMake/Android` test family. It encodes the configure/build expectations, policy settings, and helper invocations needed to verify one edge case of CMake behavior over roughly 285 source lines.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `cmake_minimum_required()`, `include()`, `foreach()`, `string()`, `endforeach()`, `function()`, `set()`, `file()`, `run_cmake()`, `if()`, `endif()`, `run_cmake_command()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/RunCMake/Android/BadSYSROOT.cmake`, `sources/cmake/Tests/RunCMake/Android/android.c`, `sources/cmake/Tests/RunCMake/Android/android.cxx`, `sources/cmake/Tests/RunCMake/Android/android.h`, `sources/cmake/Tests/RunCMake/Android/ndk-armeabi-arm.cmake`, `sources/cmake/Tests/RunCMake/Android/ndk-armeabi-thumb.cmake`. Important literal parameters include `|`, `;`, `${${v}}`, `${RunCMake_TEST_BINARY_DIR}`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `cmake_minimum_required()`, `include()`, `foreach()`, `string()`, `endforeach()`, `function()`, `set()`, `file()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/RunCMake/Android/BadSYSROOT.cmake`, `sources/cmake/Tests/RunCMake/Android/android.c`, `sources/cmake/Tests/RunCMake/Android/android.cxx`, `sources/cmake/Tests/RunCMake/Android/android.h`, `sources/cmake/Tests/RunCMake/Android/ndk-armeabi-arm.cmake`, `sources/cmake/Tests/RunCMake/Android/ndk-armeabi-thumb.cmake`, `sources/cmake/Tests/RunCMake/Android/ndk-badabi.cmake`, `sources/cmake/Tests/RunCMake/Android/ndk-badarm.cmake`. Its main concrete dependencies are the sibling fixture files it configures: `BadSYSROOT-result.txt`, `BadSYSROOT-stderr.txt`, `BadSYSROOT.cmake`, `CMakeLists.txt`, `android.c`, `android.cxx`, `android.h`, `android_lib.cxx`. External tool dependencies are CMake itself plus whatever platform/compiler SDKs the scenario intentionally probes.

## Integration Points

The file integrates into the `RunCMake/Android` test lane under `sources/cmake/Tests/RunCMake/Android`. It is wired into configuration by `sources/cmake/Tests/RunCMake/Android/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/Android/RunCMakeTest.cmake`.

## Risks

The main risk is false confidence in the scenario setup: small changes to policy defaults, platform variables, expected diagnostics, or helper-command ordering can make the test pass while no longer exercising the intended CMake edge case.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/Android/RunCMakeTest.cmake`. Relevant signals are configure-time success/failure, expected diagnostics, and whether the build graph or platform probe matches the scenario encoded by the test.
