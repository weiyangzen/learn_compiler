# Research: sources/cmake/.gitlab/ci/configure_windows_vs2019_x64.cmake

## Purpose
CTest/CMake cache seed for the `windows_vs2019_x64` CI configuration; turns feature probes, compilers, generators, packaging, or sanitizer behavior on and off before the configure stage.

## Important APIs/Data Structures
- Key cache/config variables: CMake_TEST_ANDROID_VS16, CMAKE_TESTS_CDASH_SERVER
- Primary CMake commands: include

## Control Flow
- Main branching/iteration points: if (NOT "$ENV{CMAKE_CI_NIGHTLY}" STREQUAL "") | include("${CMAKE_CURRENT_LIST_DIR}/configure_windows_vs_common.cmake")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/configure_windows_vs_common.cmake
- External/runtime dependencies mentioned in the file: CDash, CMake

## Integration Points
- Selected indirectly through `CMAKE_CONFIGURATION`; `ctest_configure.cmake` or `ctest_standalone.cmake` passes it to CMake with `-C configure_<name>.cmake`.

## Risks
- Behavior changes between branch, merge request, nightly, or scheduled contexts, which makes mis-scoped variables a common source of surprise.

## Test/Build Signals
- Publishes stage results to CDash, so configure/build/test/coverage failures should be visible there in addition to raw CI logs.

