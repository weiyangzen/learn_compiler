# Research: sources/cmake/.gitlab/ci/configure_fedora44_bullseye_coverage.cmake

## Purpose
CTest/CMake cache seed for the `fedora44_bullseye_coverage` CI configuration; turns feature probes, compilers, generators, packaging, or sanitizer behavior on and off before the configure stage.

## Important APIs/Data Structures
- Key cache/config variables: CMAKE_C_COMPILER, CMAKE_CXX_COMPILER, configure_no_sccache, CMAKE_SKIP_BOOTSTRAP_TEST, ENV{KWSYS_TEST_PROCESS_1_COUNT}, CMake_TEST_GUI, CMake_TEST_MATH_OVERFLOW, CMake_TEST_MODULE_COMPILATION
- Primary CMake commands: include

## Control Flow
- Main branching/iteration points: include("${CMAKE_CURRENT_LIST_DIR}/configure_fedora44_common.cmake")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/configure_fedora44_common.cmake
- External/runtime dependencies mentioned in the file: Git, CMake, Bullseye, sccache

## Integration Points
- Selected indirectly through `CMAKE_CONFIGURATION`; `ctest_configure.cmake` or `ctest_standalone.cmake` passes it to CMake with `-C configure_<name>.cmake`.

## Risks
- Some paths depend on internal or privileged infrastructure, so external contributors may be unable to reproduce this job locally.
- This file mutates discovery paths or toolchain selection, so ordering mistakes can silently switch compilers or pick the wrong dependency instance.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

