# Research: sources/cmake/.gitlab/ci/ctest_standalone.cmake

## Purpose
CTestscript fragment that drives the `standalone` phase of the GitLab pipeline and submits results to CDash.

## Important APIs/Data Structures
- Key cache/config variables: initial_cache, cmake_args, nproc, CTEST_TEST_TIMEOUT, CTEST_UPDATE_VERSION_ONLY, CTEST_UPDATE_COMMAND, CTEST_CONFIGURE_COMMAND, CTEST_BUILD_FLAGS
- Primary CMake commands: include, ctest_start, ctest_configure, ctest_build, ctest_test, ctest_memcheck, ctest_submit, find_package, message

## Control Flow
- Main branching/iteration points: include("${CMAKE_CURRENT_LIST_DIR}/gitlab_ci.cmake") | include("${CMAKE_CURRENT_LIST_DIR}/env_$ENV{CMAKE_CONFIGURATION}.cmake" OPTIONAL) | include(ProcessorCount) | if (NOT "$ENV{CTEST_MAX_PARALLELISM}" STREQUAL "") | if (nproc GREATER "$ENV{CTEST_MAX_PARALLELISM}") | if (NOT "$ENV{CMAKE_CI_TEST_TIMEOUT}" STREQUAL "") | if("$ENV{CMAKE_CI_BOOTSTRAP}") | elseif("$ENV{CMAKE_CONFIGURATION}" MATCHES "extdeps")
- Typical flow is initialize CTest context, perform the stage action, submit results to CDash, then fail hard on non-zero return values.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/ctest_annotation.cmake, sources/cmake/.gitlab/ci/ctest_exclusions.cmake, sources/cmake/.gitlab/ci/ctest_memcheck_prep.cmake, sources/cmake/.gitlab/ci/gitlab_ci.cmake
- External/runtime dependencies mentioned in the file: CDash, Git, CMake, CTest, Ninja, tar

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/os-linux.yml, sources/cmake/.gitlab/os-macos.yml, sources/cmake/.gitlab/os-windows.yml

## Risks
- Failure handling is intentionally strict; small environment drift can fail the whole job early instead of degrading gracefully.
- Skipping tests improves throughput but can mask regressions if exclusions stop matching the original failure mode.

## Test/Build Signals
- Publishes stage results to CDash, so configure/build/test/coverage failures should be visible there in addition to raw CI logs.
- Emits JUnit XML for test reporting.
- Writes or updates `annotations.json` links that summarize CDash navigation for the job.

