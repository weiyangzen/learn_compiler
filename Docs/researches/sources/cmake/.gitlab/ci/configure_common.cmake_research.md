# Research: sources/cmake/.gitlab/ci/configure_common.cmake

## Purpose
CTest/CMake cache seed for the `common` CI configuration; turns feature probes, compilers, generators, packaging, or sanitizer behavior on and off before the configure stage.

## Important APIs/Data Structures
- Key cache/config variables: CTEST_USE_LAUNCHERS, CMake_TEST_BOOTSTRAP, CMAKE_SKIP_INSTALL_ALL_DEPENDENCY, CMAKE_INSTALL_PREFIX, CMake_TEST_INSTALL, CTEST_TEST_CTEST, CMAKE_RUN_LONG_TESTS, CMAKE_TESTS_CDASH_SERVER
- Primary CMake commands: include

## Control Flow
- Main branching/iteration points: if("$ENV{CMAKE_CI_BOOTSTRAP}") | else() | if (NOT "$ENV{CMAKE_CI_BUILD_TYPE}" STREQUAL "") | if (NOT configure_no_sccache) | include("${CMAKE_CURRENT_LIST_DIR}/configure_sccache.cmake")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/configure_sccache.cmake
- External/runtime dependencies mentioned in the file: CDash, CMake, CTest, sccache

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/configure_debian13_iwyu.cmake, sources/cmake/.gitlab/ci/configure_debian13_makefiles_inplace.cmake, sources/cmake/.gitlab/ci/configure_extdeps_common.cmake, sources/cmake/.gitlab/ci/configure_external_test.cmake, sources/cmake/.gitlab/ci/configure_fedora44_clang_fuzzing.cmake, sources/cmake/.gitlab/ci/configure_fedora44_common.cmake, sources/cmake/.gitlab/ci/configure_fedora44_sphinx.cmake, sources/cmake/.gitlab/ci/configure_fedora44_sphinx_package.cmake
- Selected indirectly through `CMAKE_CONFIGURATION`; `ctest_configure.cmake` or `ctest_standalone.cmake` passes it to CMake with `-C configure_<name>.cmake`.

## Risks
- This file mutates discovery paths or toolchain selection, so ordering mistakes can silently switch compilers or pick the wrong dependency instance.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

