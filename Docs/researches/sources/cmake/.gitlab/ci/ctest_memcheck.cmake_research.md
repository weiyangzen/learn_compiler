# Research: sources/cmake/.gitlab/ci/ctest_memcheck.cmake

## Purpose
CTestscript fragment that drives the `memcheck` phase of the GitLab pipeline and submits results to CDash.

## Important APIs/Data Structures
- Key cache/config variables: nproc, CTEST_TEST_TIMEOUT
- Primary CMake commands: include, ctest_start, ctest_memcheck, ctest_submit, message

## Control Flow
- Main branching/iteration points: include("${CMAKE_CURRENT_LIST_DIR}/gitlab_ci.cmake") | include(ProcessorCount) | if (NOT "$ENV{CTEST_MAX_PARALLELISM}" STREQUAL "") | if (nproc GREATER "$ENV{CTEST_MAX_PARALLELISM}") | if (NOT "$ENV{CMAKE_CI_TEST_TIMEOUT}" STREQUAL "") | include("${CMAKE_CURRENT_LIST_DIR}/ctest_memcheck_prep.cmake") | include("${CMAKE_CURRENT_LIST_DIR}/ctest_exclusions.cmake") | include("${CMAKE_CURRENT_LIST_DIR}/ctest_annotation.cmake")
- Typical flow is initialize CTest context, perform the stage action, submit results to CDash, then fail hard on non-zero return values.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/ctest_annotation.cmake, sources/cmake/.gitlab/ci/ctest_exclusions.cmake, sources/cmake/.gitlab/ci/ctest_memcheck_prep.cmake, sources/cmake/.gitlab/ci/gitlab_ci.cmake
- External/runtime dependencies mentioned in the file: CDash, Git, CMake, CTest, tar

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/os-linux.yml

## Risks
- Failure handling is intentionally strict; small environment drift can fail the whole job early instead of degrading gracefully.
- Skipping tests improves throughput but can mask regressions if exclusions stop matching the original failure mode.

## Test/Build Signals
- Publishes stage results to CDash, so configure/build/test/coverage failures should be visible there in addition to raw CI logs.
- Emits JUnit XML for test reporting.
- Writes or updates `annotations.json` links that summarize CDash navigation for the job.

