# Research: sources/cmake/.gitlab/ci/configure_fedora44_common.cmake

## Purpose
CTest/CMake cache seed for the `fedora44_common` CI configuration; turns feature probes, compilers, generators, packaging, or sanitizer behavior on and off before the configure stage.

## Important APIs/Data Structures
- Key cache/config variables: BUILD_CursesDialog, BUILD_QtDialog, CMake_TEST_JQ, CMake_TEST_JSON_SCHEMA
- Primary CMake commands: include

## Control Flow
- Main branching/iteration points: include("${CMAKE_CURRENT_LIST_DIR}/configure_common.cmake")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/configure_common.cmake
- External/runtime dependencies mentioned in the file: CMake, Qt

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/configure_fedora44_asan.cmake, sources/cmake/.gitlab/ci/configure_fedora44_bullseye_coverage.cmake, sources/cmake/.gitlab/ci/configure_fedora44_clang_analyzer.cmake, sources/cmake/.gitlab/ci/configure_fedora44_clazy.cmake, sources/cmake/.gitlab/ci/configure_fedora44_gcc_gcov.cmake, sources/cmake/.gitlab/ci/configure_fedora44_makefiles_symlinked.cmake, sources/cmake/.gitlab/ci/configure_fedora44_ninja.cmake, sources/cmake/.gitlab/ci/configure_fedora44_pvs_studio.cmake
- Selected indirectly through `CMAKE_CONFIGURATION`; `ctest_configure.cmake` or `ctest_standalone.cmake` passes it to CMake with `-C configure_<name>.cmake`.

## Risks
- This file mutates discovery paths or toolchain selection, so ordering mistakes can silently switch compilers or pick the wrong dependency instance.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

