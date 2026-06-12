# Research: sources/cmake/.gitlab/rules.yml

## Purpose
GitLab CI template that defines job rules, shared variables, artifacts, or platform-specific jobs for the CMake pipeline.

## Important APIs/Data Structures
- Top-level YAML constructs: workflow, rules, variables
- Important CI variables: CI_COMMIT_REF_NAME, CMAKE_CI_PIPELINE_NAME, CI_MERGE_REQUEST_ID, CI_MERGE_REQUEST_IID, CI_PROJECT_PATH, CMAKE_CI_PROJECT_CONTINUOUS_BRANCH, CMAKE_CI_PROJECT_MAIN_BRANCH, CI_PIPELINE_SOURCE, CI_PIPELINE_SCHEDULE_DESCRIPTION, CI_COMMIT_BRANCH

## Control Flow
- GitLab evaluates this declaratively: includes and hidden job templates are merged first, then `workflow`/`rules` decide whether jobs materialize and which variables each one receives.

## Dependencies
- External/runtime dependencies mentioned in the file: Git, CMake, Qt, tar, rsync

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab-ci.yml
- Participates in the merged GitLab pipeline configuration, so variable names and hidden templates here affect many downstream jobs at once.

## Risks
- Behavior changes between branch, merge request, nightly, or scheduled contexts, which makes mis-scoped variables a common source of surprise.

## Test/Build Signals
- Build signal comes from GitLab pipeline creation, job materialization, and stage/artifact behavior after the YAML is merged.

