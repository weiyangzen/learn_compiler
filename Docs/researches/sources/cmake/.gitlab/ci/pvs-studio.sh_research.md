# Research: sources/cmake/.gitlab/ci/pvs-studio.sh

## Purpose
Tool bootstrapper that downloads or validates the `pvs-studio` dependency used by selected CI jobs and makes it available under `.gitlab/`.

## Important APIs/Data Structures
- Pinned script constants: version, shatool, sha256sum
- External tools invoked: curl, tar, sha256sum, cmake

## Control Flow
- Branching/loop structure: case "$(uname -s)-$(uname -m)" in
- The script is fail-fast: command errors abort the job immediately, so partial setup tends to surface as an early CI failure.
- Typical flow is select platform/version, download an archive, verify integrity when hashes are present, extract/install it, then clean temporary files.
- This file composes behavior by sourcing companion environment or phase-hook scripts instead of owning all logic itself.

## Dependencies
- External/runtime dependencies mentioned in the file: Git, CMake, PVS-Studio, curl, tar

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/pvs-studio-env.sh

## Risks
- Some paths depend on internal or privileged infrastructure, so external contributors may be unable to reproduce this job locally.
- Failure handling is intentionally strict; small environment drift can fail the whole job early instead of degrading gracefully.

## Test/Build Signals
- Includes an integrity-verification step, which is a strong setup signal before later stages run.

