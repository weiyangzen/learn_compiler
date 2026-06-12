# Research: sources/cmake/.gitlab/ci/configure_windows_wix_common.cmake

## Purpose
CTest/CMake cache seed for the `windows_wix_common` CI configuration; turns feature probes, compilers, generators, packaging, or sanitizer behavior on and off before the configure stage.

## Important APIs/Data Structures
- Key cache/config variables: CMake_TEST_CPACK_WIX3, CMake_TEST_CPACK_WIX4

## Control Flow
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- External/runtime dependencies mentioned in the file: CMake

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/configure_windows_arm64_vs2026_ninja.cmake, sources/cmake/.gitlab/ci/configure_windows_vs2026_x64_ninja.cmake
- Selected indirectly through `CMAKE_CONFIGURATION`; `ctest_configure.cmake` or `ctest_standalone.cmake` passes it to CMake with `-C configure_<name>.cmake`.

## Risks
- This file mutates discovery paths or toolchain selection, so ordering mistakes can silently switch compilers or pick the wrong dependency instance.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

