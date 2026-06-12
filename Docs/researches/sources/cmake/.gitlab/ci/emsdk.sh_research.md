# Research: sources/cmake/.gitlab/ci/emsdk.sh

## Purpose
Tool bootstrapper that downloads or validates the `emsdk` dependency used by selected CI jobs and makes it available under `.gitlab/`.

## Important APIs/Data Structures
- External tools invoked: curl, tar

## Control Flow
- Branching/loop structure: case "$(uname -s)-$(uname -m)" in
- The script is fail-fast: command errors abort the job immediately, so partial setup tends to surface as an early CI failure.
- Typical flow is select platform/version, download an archive, verify integrity when hashes are present, extract/install it, then clean temporary files.

## Dependencies
- External/runtime dependencies mentioned in the file: Git, Emscripten, curl, tar

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/emsdk-env.sh

## Risks
- Downloads without an adjacent integrity check are a supply-chain and reproducibility risk if upstream contents change.
- Failure handling is intentionally strict; small environment drift can fail the whole job early instead of degrading gracefully.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

