# Research: sources/cmake/.gitlab/ci/configure_fedora44_sphinx_package.cmake

## Purpose
CTest/CMake cache seed for the `fedora44_sphinx_package` CI configuration; turns feature probes, compilers, generators, packaging, or sanitizer behavior on and off before the configure stage.

## Important APIs/Data Structures
- Key cache/config variables: SPHINX_INFO, SPHINX_SINGLEHTML, SPHINX_TEXT, CMAKE_DOC_DIR, CMAKE_INSTALL_PREFIX
- Primary CMake commands: include

## Control Flow
- Main branching/iteration points: include("${CMAKE_CURRENT_LIST_DIR}/configure_sphinx.cmake") | include("${CMAKE_CURRENT_LIST_DIR}/configure_common.cmake")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/configure_common.cmake, sources/cmake/.gitlab/ci/configure_sphinx.cmake
- External/runtime dependencies mentioned in the file: CMake

## Integration Points
- Selected indirectly through `CMAKE_CONFIGURATION`; `ctest_configure.cmake` or `ctest_standalone.cmake` passes it to CMake with `-C configure_<name>.cmake`.

## Risks
- This file mutates discovery paths or toolchain selection, so ordering mistakes can silently switch compilers or pick the wrong dependency instance.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

