# Research: sources/cmake/.gitlab/ci/configure_external_test.cmake

## Purpose
CTest/CMake cache seed for the `external_test` CI configuration; turns feature probes, compilers, generators, packaging, or sanitizer behavior on and off before the configure stage.

## Important APIs/Data Structures
- Key cache/config variables: CMake_TEST_HOST_CMAKE
- Primary CMake commands: include

## Control Flow
- Main branching/iteration points: include("${CMAKE_CURRENT_LIST_DIR}/configure_common.cmake")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/configure_common.cmake
- External/runtime dependencies mentioned in the file: CMake

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/configure_cuda10.2_clang.cmake, sources/cmake/.gitlab/ci/configure_cuda10.2_nvidia.cmake, sources/cmake/.gitlab/ci/configure_cuda11.6_clang.cmake, sources/cmake/.gitlab/ci/configure_cuda11.6_nvidia.cmake, sources/cmake/.gitlab/ci/configure_cuda11.8_minimal_nvidia.cmake, sources/cmake/.gitlab/ci/configure_cuda11.8_splayed_nvidia.cmake, sources/cmake/.gitlab/ci/configure_cuda12.2_clang.cmake, sources/cmake/.gitlab/ci/configure_cuda12.2_nvidia_common.cmake
- Selected indirectly through `CMAKE_CONFIGURATION`; `ctest_configure.cmake` or `ctest_standalone.cmake` passes it to CMake with `-C configure_<name>.cmake`.

## Risks
- Primary risk is configuration drift: these files are mostly glue, so stale version pins or mismatched assumptions can break many jobs at once.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

