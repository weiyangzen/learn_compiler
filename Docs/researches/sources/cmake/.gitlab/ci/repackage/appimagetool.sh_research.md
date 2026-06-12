# Research: sources/cmake/.gitlab/ci/repackage/appimagetool.sh

## Purpose
Tool bootstrapper that downloads or validates the `appimagetool` dependency used by selected CI jobs and makes it available under `.gitlab/`.

## Important APIs/Data Structures
- External tools invoked: curl, tar, appimagetool

## Control Flow
- The script is fail-fast: command errors abort the job immediately, so partial setup tends to surface as an early CI failure.
- Typical flow is select platform/version, download an archive, verify integrity when hashes are present, extract/install it, then clean temporary files.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/appimagetool.sh
- External/runtime dependencies mentioned in the file: Git, CMake, curl, tar

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/appimagetool-env.sh, sources/cmake/.gitlab/ci/appimagetool.sh

## Risks
- Downloads without an adjacent integrity check are a supply-chain and reproducibility risk if upstream contents change.
- Failure handling is intentionally strict; small environment drift can fail the whole job early instead of degrading gracefully.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

