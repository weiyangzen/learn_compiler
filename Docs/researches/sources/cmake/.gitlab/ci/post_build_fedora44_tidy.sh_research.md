# Research: sources/cmake/.gitlab/ci/post_build_fedora44_tidy.sh

## Purpose
Configuration-specific lifecycle hook that customizes CI behavior around the standard post phase.

## Important APIs/Data Structures
- Pinned script constants: num_warnings
- External tools invoked: git

## Control Flow
- Branching/loop structure: if [ -n "$(git status --porcelain)" ]; then | if [ "$num_warnings" -ne 0 ]; then

## Dependencies
- External/runtime dependencies mentioned in the file: Git

## Integration Points
- Integration is mostly via naming conventions and the surrounding CI entrypoints.

## Risks
- Primary risk is configuration drift: these files are mostly glue, so stale version pins or mismatched assumptions can break many jobs at once.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

