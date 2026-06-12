# Research: sources/cmake/.gitlab/ci/docker/fedora44/build_iwyu.sh

## Purpose
Container bootstrap helper that builds or installs an auxiliary toolchain component used by the surrounding Fedora-based CI image.

## Important APIs/Data Structures
- Pinned script constants: llvm_full_version, llvm_version
- External tools invoked: tar, cmake, git

## Control Flow
- Branching/loop structure: if [ -d include-what-you-use/.git ]; then
- The script is fail-fast: command errors abort the job immediately, so partial setup tends to surface as an early CI failure.
- Typical flow is select platform/version, download an archive, verify integrity when hashes are present, extract/install it, then clean temporary files.
- This file composes behavior by sourcing companion environment or phase-hook scripts instead of owning all logic itself.

## Dependencies
- External/runtime dependencies mentioned in the file: Git, CMake, Ninja, tar

## Integration Points
- Integration is mostly via naming conventions and the surrounding CI entrypoints.

## Risks
- Failure handling is intentionally strict; small environment drift can fail the whole job early instead of degrading gracefully.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

