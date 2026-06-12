# Research: sources/cmake/.gitlab/ci/configure_extdeps_common.cmake

## Purpose
CTest/CMake cache seed for the `extdeps_common` CI configuration; turns feature probes, compilers, generators, packaging, or sanitizer behavior on and off before the configure stage.

## Important APIs/Data Structures
- Key cache/config variables: CMAKE_USE_SYSTEM_LIBRARIES, CMake_TEST_BOOTSTRAP, CMake_TEST_Qt6
- Primary CMake commands: include

## Control Flow
- Main branching/iteration points: include("${CMAKE_CURRENT_LIST_DIR}/configure_common.cmake")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/configure_common.cmake
- External/runtime dependencies mentioned in the file: CMake, Qt

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/configure_debian13_aarch64_extdeps.cmake, sources/cmake/.gitlab/ci/configure_debian13_extdeps.cmake, sources/cmake/.gitlab/ci/configure_fedora44_extdeps.cmake
- Selected indirectly through `CMAKE_CONFIGURATION`; `ctest_configure.cmake` or `ctest_standalone.cmake` passes it to CMake with `-C configure_<name>.cmake`.

## Risks
- Primary risk is configuration drift: these files are mostly glue, so stale version pins or mismatched assumptions can break many jobs at once.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

