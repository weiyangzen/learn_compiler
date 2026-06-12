# Research: sources/cmake/.gitlab/artifacts.yml

## Purpose
GitLab CI template that defines job rules, shared variables, artifacts, or platform-specific jobs for the CMake pipeline.

## Important APIs/Data Structures
- Top-level YAML constructs: artifacts
- Important CI variables: CMAKE_CI_BUILD_DIR, CMAKE_CI_ARTIFACTS_NAME

## Control Flow
- GitLab evaluates this declaratively: includes and hidden job templates are merged first, then `workflow`/`rules` decide whether jobs materialize and which variables each one receives.

## Dependencies
- External/runtime dependencies mentioned in the file: CDash, CMake, CTest, Qt, Bullseye, Valgrind, curl, tar

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab-ci.yml
- Participates in the merged GitLab pipeline configuration, so variable names and hidden templates here affect many downstream jobs at once.

## Risks
- Downloads without an adjacent integrity check are a supply-chain and reproducibility risk if upstream contents change.

## Test/Build Signals
- Build signal comes from GitLab pipeline creation, job materialization, and stage/artifact behavior after the YAML is merged.
- Emits JUnit XML for test reporting.
- Writes or updates `annotations.json` links that summarize CDash navigation for the job.

