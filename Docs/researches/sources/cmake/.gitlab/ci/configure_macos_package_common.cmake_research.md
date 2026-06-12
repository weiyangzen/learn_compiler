# Research: sources/cmake/.gitlab/ci/configure_macos_package_common.cmake

## Purpose
CTest/CMake cache seed for the `macos_package_common` CI configuration; turns feature probes, compilers, generators, packaging, or sanitizer behavior on and off before the configure stage.

## Important APIs/Data Structures
- Key cache/config variables: CMake_DOC_ARTIFACT_PREFIX, CMAKE_INSTALL_PREFIX, CMAKE_DOC_DIR, CPACK_DMG_FORMAT, CMAKE_OSX_ARCHITECTURES, BUILD_CursesDialog, BUILD_QtDialog, CMake_GUI_DISTRIBUTE_WITH_Qt_LGPL
- Primary CMake commands: include

## Control Flow
- Main branching/iteration points: include("${CMAKE_CURRENT_LIST_DIR}/configure_macos_common.cmake") | include("${CMAKE_CURRENT_LIST_DIR}/configure_common.cmake")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/configure_common.cmake, sources/cmake/.gitlab/ci/configure_macos_common.cmake
- External/runtime dependencies mentioned in the file: Git, CMake, Qt, sccache

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/configure_macos10.10_package.cmake, sources/cmake/.gitlab/ci/configure_macos_package.cmake
- Selected indirectly through `CMAKE_CONFIGURATION`; `ctest_configure.cmake` or `ctest_standalone.cmake` passes it to CMake with `-C configure_<name>.cmake`.

## Risks
- This file mutates discovery paths or toolchain selection, so ordering mistakes can silently switch compilers or pick the wrong dependency instance.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

