# Research: sources/cmake/.gitlab/os-macos.yml

## Purpose
GitLab CI template that defines job rules, shared variables, artifacts, or platform-specific jobs for the CMake pipeline.

## Important APIs/Data Structures
- Top-level YAML constructs: variables, extends, script
- Important CI variables: CI_BUILDS_DIR, CI_CONCURRENT_ID, CI_CONCURRENCY_ID, PWD, CMAKE_PREFIX_PATH, LAUNCHER

## Control Flow
- GitLab evaluates this declaratively: includes and hidden job templates are merged first, then `workflow`/`rules` decide whether jobs materialize and which variables each one receives.
- Job inheritance and dependency edges are the effective control flow: downstream jobs reuse templates and wait on declared prerequisites.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/cmake-env.sh, sources/cmake/.gitlab/ci/ctest_build.cmake, sources/cmake/.gitlab/ci/ctest_configure.cmake, sources/cmake/.gitlab/ci/ctest_standalone.cmake, sources/cmake/.gitlab/ci/ctest_test.cmake, sources/cmake/.gitlab/ci/download_qt.cmake, sources/cmake/.gitlab/ci/env.sh, sources/cmake/.gitlab/ci/ninja-env.sh
- External/runtime dependencies mentioned in the file: Git, CMake, CTest, Ninja, FASTBuild, Qt, sccache, tar

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab-ci.yml
- Participates in the merged GitLab pipeline configuration, so variable names and hidden templates here affect many downstream jobs at once.

## Risks
- This file mutates discovery paths or toolchain selection, so ordering mistakes can silently switch compilers or pick the wrong dependency instance.

## Test/Build Signals
- Build signal comes from GitLab pipeline creation, job materialization, and stage/artifact behavior after the YAML is merged.

