# Research: sources/cmake/Tests/RunCMake/Android/common.cmake

## Purpose

`common.cmake` defines a focused `RunCMake` scenario in the `RunCMake/Android` test family. It encodes the configure/build expectations, policy settings, and helper invocations needed to verify one edge case of CMake behavior over roughly 140 source lines.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `enable_language()`, `if()`, `message()`, `endif()`, `set()`, `list()`, `foreach()`, `endforeach()`, `string()`, `elseif()`, `add_definitions()`, `execute_process()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/RunCMake/Android/android.c`, `sources/cmake/Tests/RunCMake/Android/android.cxx`, `sources/cmake/Tests/RunCMake/Android/android.h`, `sources/cmake/Tests/RunCMake/Android/android_lib.cxx`, `sources/cmake/Tests/RunCMake/Android/android_sysinc.c`, `sources/cmake/Tests/RunCMake/Android/android_sysinc.cxx`. Important literal parameters include `CMake variable 'ANDROID' is not set to a true value.`, `${CMAKE_CXX_ANDROID_TOOLCHAIN_PREFIX}ar${CMAKE_CXX_ANDROID_TOOLCHAIN_SUFFIX}`, `${CMAKE_CXX_ANDROID_TOOLCHAIN_PREFIX}ld${CMAKE_CXX_ANDROID_TOOLCHAIN_SUFFIX}`, `${CMAKE_C_ANDROID_TOOLCHAIN_PREFIX}gcc${CMAKE_C_ANDROID_TOOLCHAIN_SUFFIX}`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `enable_language()`, `if()`, `message()`, `endif()`, `set()`, `list()`, `foreach()`, `endforeach()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

It participates in the `RunCMake` driver rooted at `sources/cmake/Tests/RunCMake/Android/RunCMakeTest.cmake`. The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/RunCMake/Android/android.c`, `sources/cmake/Tests/RunCMake/Android/android.cxx`, `sources/cmake/Tests/RunCMake/Android/android.h`, `sources/cmake/Tests/RunCMake/Android/android_lib.cxx`, `sources/cmake/Tests/RunCMake/Android/android_sysinc.c`, `sources/cmake/Tests/RunCMake/Android/android_sysinc.cxx`, `sources/cmake/Tests/RunCMake/Android/check_binary.cmake`. Its main concrete dependencies are the sibling fixture files it configures: `BadSYSROOT-result.txt`, `BadSYSROOT-stderr.txt`, `BadSYSROOT.cmake`, `CMakeLists.txt`, `RunCMakeTest.cmake`, `android.c`, `android.cxx`, `android.h`. External tool dependencies are CMake itself plus whatever platform/compiler SDKs the scenario intentionally probes.

## Integration Points

The file integrates into the `RunCMake/Android` test lane under `sources/cmake/Tests/RunCMake/Android`. It is wired into configuration by `sources/cmake/Tests/RunCMake/Android/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/Android/RunCMakeTest.cmake`.

## Risks

The main risk is false confidence in the scenario setup: small changes to policy defaults, platform variables, expected diagnostics, or helper-command ordering can make the test pass while no longer exercising the intended CMake edge case.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/Android/RunCMakeTest.cmake`. Relevant signals are configure-time success/failure, expected diagnostics, and whether the build graph or platform probe matches the scenario encoded by the test.
