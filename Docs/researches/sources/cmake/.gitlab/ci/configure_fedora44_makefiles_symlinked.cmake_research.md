# Research: sources/cmake/.gitlab/ci/configure_fedora44_makefiles_symlinked.cmake

## Purpose
CTest/CMake cache seed for the `fedora44_makefiles_symlinked` CI configuration; turns feature probes, compilers, generators, packaging, or sanitizer behavior on and off before the configure stage.

## Important APIs/Data Structures
- Key cache/config variables: CMake_QT_MAJOR_VERSION, CMake_TEST_GUI
- Primary CMake commands: include

## Control Flow
- Main branching/iteration points: include("${CMAKE_CURRENT_LIST_DIR}/configure_symlinked_common.cmake") | include("${CMAKE_CURRENT_LIST_DIR}/configure_fedora44_common.cmake")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/configure_fedora44_common.cmake, sources/cmake/.gitlab/ci/configure_symlinked_common.cmake
- External/runtime dependencies mentioned in the file: CMake, Qt

## Integration Points
- Selected indirectly through `CMAKE_CONFIGURATION`; `ctest_configure.cmake` or `ctest_standalone.cmake` passes it to CMake with `-C configure_<name>.cmake`.

## Risks
- Primary risk is configuration drift: these files are mostly glue, so stale version pins or mismatched assumptions can break many jobs at once.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

