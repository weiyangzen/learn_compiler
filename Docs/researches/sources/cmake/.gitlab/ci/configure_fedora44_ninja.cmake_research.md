# Research: sources/cmake/.gitlab/ci/configure_fedora44_ninja.cmake

## Purpose
CTest/CMake cache seed for the `fedora44_ninja` CI configuration; turns feature probes, compilers, generators, packaging, or sanitizer behavior on and off before the configure stage.

## Important APIs/Data Structures
- Key cache/config variables: CMake_TEST_GUI, CMake_TEST_CPACK_APPIMAGE, CMake_TEST_CPACK_APPIMAGE_RUNTIME_FILE, CMake_TEST_ISPC, CMake_TEST_LOCALE_CHARSET, CMake_TEST_LOCALE_C_UTF8, CMake_TEST_MATH_OVERFLOW, CMake_TEST_MODULE_COMPILATION
- Primary CMake commands: include

## Control Flow
- Main branching/iteration points: if (NOT "$ENV{CMAKE_CI_NIGHTLY}" STREQUAL "") | include("${CMAKE_CURRENT_LIST_DIR}/configure_fedora44_common.cmake")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/configure_fedora44_common.cmake
- External/runtime dependencies mentioned in the file: Git, CMake, Qt

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/configure_fedora44_ninja_instrumentation.cmake, sources/cmake/.gitlab/ci/configure_fedora44_ninja_valgrind.cmake
- Selected indirectly through `CMAKE_CONFIGURATION`; `ctest_configure.cmake` or `ctest_standalone.cmake` passes it to CMake with `-C configure_<name>.cmake`.

## Risks
- Some paths depend on internal or privileged infrastructure, so external contributors may be unable to reproduce this job locally.
- Behavior changes between branch, merge request, nightly, or scheduled contexts, which makes mis-scoped variables a common source of surprise.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

