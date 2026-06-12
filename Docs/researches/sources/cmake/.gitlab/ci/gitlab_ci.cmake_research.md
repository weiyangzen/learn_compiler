# Research: sources/cmake/.gitlab/ci/gitlab_ci.cmake

## Purpose
Build/CI support file `gitlab_ci.cmake` used by the CMake project pipeline.

## Important APIs/Data Structures
- Key cache/config variables: CTEST_SOURCE_DIRECTORY, CTEST_BINARY_DIRECTORY, CTEST_BUILD_NAME, CTEST_SITE, ctest_model, CTEST_BUILD_CONFIGURATION, CTEST_CONFIGURATION_TYPE, CTEST_CMAKE_GENERATOR
- Primary CMake commands: message

## Control Flow
- Main branching/iteration points: if (NOT DEFINED "ENV{GITLAB_CI}") | if("$ENV{CMAKE_CI_IN_SYMLINK_TREE}") | if("$ENV{CMAKE_CI_INPLACE}") | elseif("$ENV{CMAKE_CI_IN_SYMLINK_TREE}") | else() | if (NOT "$ENV{CTEST_SOURCE_SUBDIRECTORY}" STREQUAL "") | if ("$ENV{CMAKE_CONFIGURATION}" STREQUAL "") | if(NOT "$ENV{CMAKE_CI_BUILD_NAME}" STREQUAL "")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- External/runtime dependencies mentioned in the file: Git, CMake, CTest, Ninja

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/ctest_build.cmake, sources/cmake/.gitlab/ci/ctest_configure.cmake, sources/cmake/.gitlab/ci/ctest_coverage.cmake, sources/cmake/.gitlab/ci/ctest_memcheck.cmake, sources/cmake/.gitlab/ci/ctest_standalone.cmake, sources/cmake/.gitlab/ci/ctest_test.cmake

## Risks
- Failure handling is intentionally strict; small environment drift can fail the whole job early instead of degrading gracefully.
- Behavior changes between branch, merge request, nightly, or scheduled contexts, which makes mis-scoped variables a common source of surprise.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

