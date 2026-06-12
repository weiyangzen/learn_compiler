# Research: sources/cmake/.gitlab/ci/configure_macos_arm64_ninja.cmake

## Purpose
CTest/CMake cache seed for the `macos_arm64_ninja` CI configuration; turns feature probes, compilers, generators, packaging, or sanitizer behavior on and off before the configure stage.

## Important APIs/Data Structures
- Key cache/config variables: CMake_TEST_C_STANDARDS, CMake_TEST_CXX_STANDARDS, CMake_TEST_FindOpenAL, CMake_TEST_FindOpenMP, CMake_TEST_FindOpenMP_C, CMake_TEST_FindOpenMP_CXX, CMake_TEST_GUI, CMake_TEST_LOCALE_CHARSET
- Primary CMake commands: include

## Control Flow
- Main branching/iteration points: include("${CMAKE_CURRENT_LIST_DIR}/configure_macos_common.cmake") | include("${CMAKE_CURRENT_LIST_DIR}/configure_common.cmake")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/configure_common.cmake, sources/cmake/.gitlab/ci/configure_macos_common.cmake
- External/runtime dependencies mentioned in the file: Git, CMake

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/configure_macos_arm64_ninja_symlinked.cmake
- Selected indirectly through `CMAKE_CONFIGURATION`; `ctest_configure.cmake` or `ctest_standalone.cmake` passes it to CMake with `-C configure_<name>.cmake`.

## Risks
- Primary risk is configuration drift: these files are mostly glue, so stale version pins or mismatched assumptions can break many jobs at once.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

