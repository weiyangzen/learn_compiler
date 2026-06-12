# Research: sources/cmake/.gitlab/ci/docker/debian13-x86_64/install_iwyu.sh

## Purpose
Build/CI support file `install_iwyu.sh` used by the CMake project pipeline.

## Important APIs/Data Structures
- Pinned script constants: llvm_version
- External tools invoked: tar, cmake, git, apt-get

## Control Flow
- The script is fail-fast: command errors abort the job immediately, so partial setup tends to surface as an early CI failure.
- Typical flow is select platform/version, download an archive, verify integrity when hashes are present, extract/install it, then clean temporary files.
- This file composes behavior by sourcing companion environment or phase-hook scripts instead of owning all logic itself.

## Dependencies
- External/runtime dependencies mentioned in the file: Git, CMake, Ninja, tar, apt-get

## Integration Points
- Integration is mostly via naming conventions and the surrounding CI entrypoints.

## Risks
- Failure handling is intentionally strict; small environment drift can fail the whole job early instead of degrading gracefully.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

