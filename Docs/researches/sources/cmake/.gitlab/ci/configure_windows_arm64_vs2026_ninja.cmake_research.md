# Research: sources/cmake/.gitlab/ci/configure_windows_arm64_vs2026_ninja.cmake

## Purpose
CTest/CMake cache seed for the `windows_arm64_vs2026_ninja` CI configuration; turns feature probes, compilers, generators, packaging, or sanitizer behavior on and off before the configure stage.

## Important APIs/Data Structures
- Key cache/config variables: CMake_TEST_GUI, BUILD_QtDialog, CMAKE_PREFIX_PATH, CMake_TEST_TLS_VERIFY_URL, CMake_TEST_TLS_VERIFY_URL_BAD, CMake_TEST_TLS_VERSION, CMake_TEST_TLS_VERSION_URL_BAD
- Primary CMake commands: include

## Control Flow
- Main branching/iteration points: include("${CMAKE_CURRENT_LIST_DIR}/configure_windows_msvc_cxx_modules_common.cmake") | include("${CMAKE_CURRENT_LIST_DIR}/configure_windows_wix_common.cmake") | include("${CMAKE_CURRENT_LIST_DIR}/configure_windows_vs_common_ninja.cmake")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/configure_windows_msvc_cxx_modules_common.cmake, sources/cmake/.gitlab/ci/configure_windows_vs_common_ninja.cmake, sources/cmake/.gitlab/ci/configure_windows_wix_common.cmake
- External/runtime dependencies mentioned in the file: Git, CMake, Ninja, Qt

## Integration Points
- Selected indirectly through `CMAKE_CONFIGURATION`; `ctest_configure.cmake` or `ctest_standalone.cmake` passes it to CMake with `-C configure_<name>.cmake`.

## Risks
- This file mutates discovery paths or toolchain selection, so ordering mistakes can silently switch compilers or pick the wrong dependency instance.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

