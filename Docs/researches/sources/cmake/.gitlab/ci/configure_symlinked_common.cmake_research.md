# Research: sources/cmake/.gitlab/ci/configure_symlinked_common.cmake

## Purpose
CTest/CMake cache seed for the `symlinked_common` CI configuration; turns feature probes, compilers, generators, packaging, or sanitizer behavior on and off before the configure stage.

## Important APIs/Data Structures
- Primary CMake commands: message

## Control Flow
- Main branching/iteration points: if(NOT CMAKE_SOURCE_DIR STREQUAL "$ENV{CI_PROJECT_DIR}/work/cmake") | if(NOT CMAKE_BINARY_DIR STREQUAL "$ENV{CI_PROJECT_DIR}/work/build")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- External/runtime dependencies mentioned in the file: CMake

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/configure_debian13_ninja_multi_symlinked.cmake, sources/cmake/.gitlab/ci/configure_fedora44_makefiles_symlinked.cmake, sources/cmake/.gitlab/ci/configure_macos_arm64_ninja_symlinked.cmake, sources/cmake/.gitlab/ci/configure_macos_arm64_xcode_symlinked.cmake
- Selected indirectly through `CMAKE_CONFIGURATION`; `ctest_configure.cmake` or `ctest_standalone.cmake` passes it to CMake with `-C configure_<name>.cmake`.

## Risks
- Failure handling is intentionally strict; small environment drift can fail the whole job early instead of degrading gracefully.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

