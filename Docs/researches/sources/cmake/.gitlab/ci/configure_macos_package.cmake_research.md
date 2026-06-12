# Research: sources/cmake/.gitlab/ci/configure_macos_package.cmake

## Purpose
CTest/CMake cache seed for the `macos_package` CI configuration; turns feature probes, compilers, generators, packaging, or sanitizer behavior on and off before the configure stage.

## Important APIs/Data Structures
- Key cache/config variables: CPACK_SYSTEM_NAME, CMAKE_OSX_DEPLOYMENT_TARGET, CMake_GUI_OSX_DEPLOYMENT_TARGET, CMAKE_C_STANDARD, CMAKE_CXX_STANDARD
- Primary CMake commands: include

## Control Flow
- Main branching/iteration points: include("${CMAKE_CURRENT_LIST_DIR}/configure_macos_package_common.cmake")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/configure_macos_package_common.cmake
- External/runtime dependencies mentioned in the file: CMake, tar

## Integration Points
- Selected indirectly through `CMAKE_CONFIGURATION`; `ctest_configure.cmake` or `ctest_standalone.cmake` passes it to CMake with `-C configure_<name>.cmake`.

## Risks
- Primary risk is configuration drift: these files are mostly glue, so stale version pins or mismatched assumptions can break many jobs at once.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

