# Research: sources/cmake/.gitlab/ci/ctest_exclusions.cmake

## Purpose
CTestscript fragment that drives the `exclusions` phase of the GitLab pipeline and submits results to CDash.

## Important APIs/Data Structures
- Key cache/config variables: test_exclusions

## Control Flow
- Main branching/iteration points: if (CTEST_CMAKE_GENERATOR MATCHES "Visual Studio") | if ("$ENV{CMAKE_CONFIGURATION}" MATCHES "_asan") | if ("$ENV{CMAKE_CONFIGURATION}" MATCHES "_jom") | if ("$ENV{CMAKE_CONFIGURATION}" MATCHES "_valgrind") | if ("$ENV{CMAKE_CONFIGURATION}" MATCHES "^macos_x86_64_") | if ("$ENV{CMAKE_CONFIGURATION}" STREQUAL "windows_orangec7.10") | elseif ("$ENV{CMAKE_CONFIGURATION}" STREQUAL "windows_orangec7.0") | if ("$ENV{CMAKE_CONFIGURATION}" MATCHES "windows_clang_fastbuild")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- External/runtime dependencies mentioned in the file: Git, CMake, CTest, Ninja, FASTBuild, Qt, Valgrind

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/ctest_memcheck.cmake, sources/cmake/.gitlab/ci/ctest_standalone.cmake, sources/cmake/.gitlab/ci/ctest_test.cmake

## Risks
- Skipping tests improves throughput but can mask regressions if exclusions stop matching the original failure mode.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

