# Research: sources/cmake/.gitlab/ci/configure_fedora44_ninja_valgrind.cmake

## Purpose
CTest/CMake cache seed for the `fedora44_ninja_valgrind` CI configuration; turns feature probes, compilers, generators, packaging, or sanitizer behavior on and off before the configure stage.

## Important APIs/Data Structures
- Key cache/config variables: CMake_TEST_Qt5, CMake_TEST_Qt6
- Primary CMake commands: include

## Control Flow
- Main branching/iteration points: include("${CMAKE_CURRENT_LIST_DIR}/configure_fedora44_valgrind.cmake") | include("${CMAKE_CURRENT_LIST_DIR}/configure_fedora44_ninja.cmake") | include("${CMAKE_CURRENT_LIST_DIR}/configure_external_test.cmake")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/configure_external_test.cmake, sources/cmake/.gitlab/ci/configure_fedora44_ninja.cmake, sources/cmake/.gitlab/ci/configure_fedora44_valgrind.cmake
- External/runtime dependencies mentioned in the file: CMake, Ninja, Qt, Valgrind

## Integration Points
- Selected indirectly through `CMAKE_CONFIGURATION`; `ctest_configure.cmake` or `ctest_standalone.cmake` passes it to CMake with `-C configure_<name>.cmake`.

## Risks
- Primary risk is configuration drift: these files are mostly glue, so stale version pins or mismatched assumptions can break many jobs at once.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

