# Research: sources/cmake/.gitlab/ci/ctest_configure.cmake

## Purpose
CTestscript fragment that drives the `configure` phase of the GitLab pipeline and submits results to CDash.

## Important APIs/Data Structures
- Key cache/config variables: cmake_args, CTEST_UPDATE_VERSION_ONLY, CTEST_UPDATE_COMMAND
- Primary CMake commands: include, ctest_start, ctest_configure, ctest_submit, find_package, message

## Control Flow
- Main branching/iteration points: include("${CMAKE_CURRENT_LIST_DIR}/gitlab_ci.cmake") | include("${CMAKE_CURRENT_LIST_DIR}/ctest_annotation.cmake") | if (configure_result)
- Typical flow is initialize CTest context, perform the stage action, submit results to CDash, then fail hard on non-zero return values.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/ctest_annotation.cmake, sources/cmake/.gitlab/ci/gitlab_ci.cmake
- External/runtime dependencies mentioned in the file: CDash, Git, CMake, CTest, tar

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/os-linux.yml, sources/cmake/.gitlab/os-macos.yml, sources/cmake/.gitlab/os-windows.yml

## Risks
- Failure handling is intentionally strict; small environment drift can fail the whole job early instead of degrading gracefully.

## Test/Build Signals
- Publishes stage results to CDash, so configure/build/test/coverage failures should be visible there in addition to raw CI logs.
- Writes or updates `annotations.json` links that summarize CDash navigation for the job.

