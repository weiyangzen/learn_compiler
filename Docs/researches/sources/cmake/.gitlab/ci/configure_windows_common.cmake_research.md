# Research: sources/cmake/.gitlab/ci/configure_windows_common.cmake

## Purpose
CTest/CMake cache seed for the `windows_common` CI configuration; turns feature probes, compilers, generators, packaging, or sanitizer behavior on and off before the configure stage.

## Important APIs/Data Structures
- Key cache/config variables: BUILD_QtDialog, BUILD_CursesDialog, CMAKE_PREFIX_PATH, CMake_TEST_Java, CMake_TEST_LOCALE_CHARSET, CMake_TEST_LOCALE_C_UTF8, Python_FIND_REGISTRY
- Primary CMake commands: include

## Control Flow
- Main branching/iteration points: include("${CMAKE_CURRENT_LIST_DIR}/configure_common.cmake")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/configure_common.cmake
- External/runtime dependencies mentioned in the file: Git, CMake, Qt

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/configure_windows_vs2026_x64_pch.cmake, sources/cmake/.gitlab/ci/configure_windows_vs_common_ninja.cmake
- Selected indirectly through `CMAKE_CONFIGURATION`; `ctest_configure.cmake` or `ctest_standalone.cmake` passes it to CMake with `-C configure_<name>.cmake`.

## Risks
- This file mutates discovery paths or toolchain selection, so ordering mistakes can silently switch compilers or pick the wrong dependency instance.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

