# Research: sources/cmake/.gitlab/os-linux.yml

## Purpose
GitLab CI template that defines job rules, shared variables, artifacts, or platform-specific jobs for the CMake pipeline.

## Important APIs/Data Structures
- Top-level YAML constructs: variables, needs, extends, script, image
- Important CI variables: CI_BUILDS_DIR, CI_PROJECT_DIR, CMAKE_CI_INTELCOMPILER_IMAGE_TAG, LAUNCHER, CMAKE_ARCH, PWD, BOOTSTRAP_ARGS, CM, CMAKE_CI_SPHINX_QTHELP, CMAKE_CI_SPHINX_OUTDATED

## Control Flow
- GitLab evaluates this declaratively: includes and hidden job templates are merged first, then `workflow`/`rules` decide whether jobs materialize and which variables each one receives.
- Job inheritance and dependency edges are the effective control flow: downstream jobs reuse templates and wait on declared prerequisites.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/cmake-env.sh, sources/cmake/.gitlab/ci/cmake_version.sh, sources/cmake/.gitlab/ci/cmake_version_update.sh, sources/cmake/.gitlab/ci/codespell.bash, sources/cmake/.gitlab/ci/ctest_build.cmake, sources/cmake/.gitlab/ci/ctest_configure.cmake, sources/cmake/.gitlab/ci/ctest_coverage.cmake, sources/cmake/.gitlab/ci/ctest_memcheck.cmake
- External/runtime dependencies mentioned in the file: Git, CMake, CTest, Ninja, FASTBuild, Qt, Bullseye, PVS-Studio, sccache, Valgrind

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab-ci.yml
- Participates in the merged GitLab pipeline configuration, so variable names and hidden templates here affect many downstream jobs at once.

## Risks
- Some paths depend on internal or privileged infrastructure, so external contributors may be unable to reproduce this job locally.
- This file mutates discovery paths or toolchain selection, so ordering mistakes can silently switch compilers or pick the wrong dependency instance.

## Test/Build Signals
- Build signal comes from GitLab pipeline creation, job materialization, and stage/artifact behavior after the YAML is merged.

