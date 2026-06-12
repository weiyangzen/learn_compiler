# Research: sources/cmake/.gitlab/ci/ctest_build.cmake

## Purpose
CTestscript fragment that drives the `build` phase of the GitLab pipeline and submits results to CDash.

## Important APIs/Data Structures
- Key cache/config variables: nproc, CTEST_BUILD_FLAGS, ctest_build_args, iwyu_source_target, iwyu_source_name
- Primary CMake commands: include, ctest_start, ctest_build, ctest_submit, message

## Control Flow
- Main branching/iteration points: include("${CMAKE_CURRENT_LIST_DIR}/gitlab_ci.cmake") | include(ProcessorCount) | if (NOT "$ENV{CTEST_MAX_PARALLELISM}" STREQUAL "") | if (nproc GREATER "$ENV{CTEST_MAX_PARALLELISM}") | if (CTEST_CMAKE_GENERATOR STREQUAL "Unix Makefiles") | elseif (CTEST_CMAKE_GENERATOR MATCHES "Ninja") | if (iwyu_source_name AND "$ENV{CMAKE_CONFIGURATION}" MATCHES "iwyu") | if (NOT iwyu_source_target)
- Typical flow is initialize CTest context, perform the stage action, submit results to CDash, then fail hard on non-zero return values.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/ctest_annotation.cmake, sources/cmake/.gitlab/ci/gitlab_ci.cmake
- External/runtime dependencies mentioned in the file: CDash, Git, CMake, CTest, Ninja, tar

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/os-linux.yml, sources/cmake/.gitlab/os-macos.yml, sources/cmake/.gitlab/os-windows.yml

## Risks
- Failure handling is intentionally strict; small environment drift can fail the whole job early instead of degrading gracefully.

## Test/Build Signals
- Publishes stage results to CDash, so configure/build/test/coverage failures should be visible there in addition to raw CI logs.
- Writes or updates `annotations.json` links that summarize CDash navigation for the job.

