# Research: sources/cmake/.gitlab/ci/extdeps-linux.sh

## Purpose
Build/CI support file `extdeps-linux.sh` used by the CMake project pipeline.

## Important APIs/Data Structures
- Exported environment variables: PATH
- Pinned script constants: shatool, cmake_sha256sum, cmake_platform, cmake_filename, cmake_tarball
- External tools invoked: curl, tar, sha256sum, cmake, git

## Control Flow
- Branching/loop structure: case "$(uname -s)-$(uname -m)" in
- The script is fail-fast: command errors abort the job immediately, so partial setup tends to surface as an early CI failure.
- Typical flow is select platform/version, download an archive, verify integrity when hashes are present, extract/install it, then clean temporary files.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/cmake.sh
- External/runtime dependencies mentioned in the file: Git, CMake, curl, tar

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/env_extdeps_common.sh

## Risks
- Failure handling is intentionally strict; small environment drift can fail the whole job early instead of degrading gracefully.
- This file mutates discovery paths or toolchain selection, so ordering mistakes can silently switch compilers or pick the wrong dependency instance.

## Test/Build Signals
- Includes an integrity-verification step, which is a strong setup signal before later stages run.

