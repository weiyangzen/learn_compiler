# Research: sources/cmake/.gitlab/upload.yml

## Purpose
GitLab CI template that defines job rules, shared variables, artifacts, or platform-specific jobs for the CMake pipeline.

## Important APIs/Data Structures
- Top-level YAML constructs: script, image
- Important CI variables: RSYNC_BINARY_KEY, RSYNC_DESTINATION, RSYNC_HELP_KEY

## Control Flow
- GitLab evaluates this declaratively: includes and hidden job templates are merged first, then `workflow`/`rules` decide whether jobs materialize and which variables each one receives.

## Dependencies
- External/runtime dependencies mentioned in the file: CMake, dnf, rsync, ssh

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab-ci.yml
- Participates in the merged GitLab pipeline configuration, so variable names and hidden templates here affect many downstream jobs at once.

## Risks
- Primary risk is configuration drift: these files are mostly glue, so stale version pins or mismatched assumptions can break many jobs at once.

## Test/Build Signals
- Build signal comes from GitLab pipeline creation, job materialization, and stage/artifact behavior after the YAML is merged.

