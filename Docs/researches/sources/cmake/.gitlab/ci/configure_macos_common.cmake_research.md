# Research: sources/cmake/.gitlab/ci/configure_macos_common.cmake

## Purpose
CTest/CMake cache seed for the `macos_common` CI configuration; turns feature probes, compilers, generators, packaging, or sanitizer behavior on and off before the configure stage.

## Important APIs/Data Structures
- Key cache/config variables: CMake_TEST_Java, CMAKE_BUILD_WITH_INSTALL_RPATH, BUILD_QtDialog, CMake_TEST_XCTest_DEPLOYMENT_TARGET, CMake_TEST_APPLE_SILICON

## Control Flow
- Main branching/iteration points: if("$ENV{CMAKE_CONFIGURATION}" MATCHES "macos_arm64") | else()
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- External/runtime dependencies mentioned in the file: CMake, CTest, Qt, tar

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/configure_macos_arm64_fastbuild.cmake, sources/cmake/.gitlab/ci/configure_macos_arm64_ninja.cmake, sources/cmake/.gitlab/ci/configure_macos_arm64_ninja_multi.cmake, sources/cmake/.gitlab/ci/configure_macos_arm64_pch.cmake, sources/cmake/.gitlab/ci/configure_macos_arm64_xcode.cmake, sources/cmake/.gitlab/ci/configure_macos_arm64_xcode_ub.cmake, sources/cmake/.gitlab/ci/configure_macos_package_common.cmake, sources/cmake/.gitlab/ci/configure_macos_x86_64_makefiles.cmake
- Selected indirectly through `CMAKE_CONFIGURATION`; `ctest_configure.cmake` or `ctest_standalone.cmake` passes it to CMake with `-C configure_<name>.cmake`.

## Risks
- Primary risk is configuration drift: these files are mostly glue, so stale version pins or mismatched assumptions can break many jobs at once.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

