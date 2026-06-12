# Research: sources/cmake/.gitlab/ci/sccache.sh

## Purpose
Tool bootstrapper that downloads or validates the `sccache` dependency used by selected CI jobs and makes it available under `.gitlab/`.

## Important APIs/Data Structures
- Pinned script constants: version, build_date, shatool, sha256sum, platform, filename, url
- External tools invoked: curl, sha256sum, shasum

## Control Flow
- Branching/loop structure: case "$( uname -s )-$(uname -m)" in
- The script is fail-fast: command errors abort the job immediately, so partial setup tends to surface as an early CI failure.
- Typical flow is select platform/version, download an archive, verify integrity when hashes are present, extract/install it, then clean temporary files.

## Dependencies
- External/runtime dependencies mentioned in the file: Git, sccache, curl

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/sccache-env.sh, sources/cmake/.gitlab/os-linux.yml, sources/cmake/.gitlab/os-macos.yml

## Risks
- Failure handling is intentionally strict; small environment drift can fail the whole job early instead of degrading gracefully.

## Test/Build Signals
- Includes an integrity-verification step, which is a strong setup signal before later stages run.

