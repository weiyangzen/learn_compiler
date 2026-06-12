# Research: sources/cmake/.gitlab/ci/configure_windows_vs_common.cmake

## Purpose
CTest/CMake cache seed for the `windows_vs_common` CI configuration; turns feature probes, compilers, generators, packaging, or sanitizer behavior on and off before the configure stage.

## Important APIs/Data Structures
- Key cache/config variables: CMake_TEST_WIX_NO_VERIFY, CMake_TEST_FindODBC, CMake_TEST_FindOpenMP, CMake_TEST_FindOpenMP_C, CMake_TEST_FindOpenMP_CXX, CMake_TEST_FindOpenMP_Fortran, CMake_TEST_FindPatch, CMake_TEST_Java
- Primary CMake commands: include

## Control Flow
- Main branching/iteration points: include("${CMAKE_CURRENT_LIST_DIR}/configure_external_test.cmake")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/configure_external_test.cmake
- External/runtime dependencies mentioned in the file: CMake

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/configure_windows_arm64_vs2022.cmake, sources/cmake/.gitlab/ci/configure_windows_arm64_vs2026.cmake, sources/cmake/.gitlab/ci/configure_windows_vs2019_x64.cmake, sources/cmake/.gitlab/ci/configure_windows_vs2022_x64.cmake, sources/cmake/.gitlab/ci/configure_windows_vs2026_x64.cmake
- Selected indirectly through `CMAKE_CONFIGURATION`; `ctest_configure.cmake` or `ctest_standalone.cmake` passes it to CMake with `-C configure_<name>.cmake`.

## Risks
- Primary risk is configuration drift: these files are mostly glue, so stale version pins or mismatched assumptions can break many jobs at once.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

