# Research: sources/cmake/.gitlab/ci/ispc.sh

## Purpose
Tool bootstrapper that downloads or validates the `ispc` dependency used by selected CI jobs and makes it available under `.gitlab/`.

## Important APIs/Data Structures
- Pinned script constants: version, shatool, sha256sum, platform, filename, tarball
- External tools invoked: curl, tar, sha256sum, shasum

## Control Flow
- Branching/loop structure: case "$(uname -s)-$(uname -m)" in
- The script is fail-fast: command errors abort the job immediately, so partial setup tends to surface as an early CI failure.
- Typical flow is select platform/version, download an archive, verify integrity when hashes are present, extract/install it, then clean temporary files.

## Dependencies
- External/runtime dependencies mentioned in the file: Git, curl, tar

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/ispc-env.sh

## Risks
- Failure handling is intentionally strict; small environment drift can fail the whole job early instead of degrading gracefully.

## Test/Build Signals
- Includes an integrity-verification step, which is a strong setup signal before later stages run.

