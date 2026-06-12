# Research: sources/cmake/.gitlab/ci/ninja.sh

## Purpose
Tool bootstrapper that downloads or validates the `ninja` dependency used by selected CI jobs and makes it available under `.gitlab/`.

## Important APIs/Data Structures
- Pinned script constants: version, shatool, sha256sum, tarball
- External tools invoked: curl, tar, sha256sum, shasum, cmake

## Control Flow
- Branching/loop structure: if test "$CMAKE_CI_JOB_NIGHTLY_NINJA" = "true" -a "$CMAKE_CI_NIGHTLY" = "true"; then | case "$(uname -s)-$(uname -m)" in
- The script is fail-fast: command errors abort the job immediately, so partial setup tends to surface as an early CI failure.
- Typical flow is select platform/version, download an archive, verify integrity when hashes are present, extract/install it, then clean temporary files.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/ninja-nightly.sh
- External/runtime dependencies mentioned in the file: Git, CMake, Ninja, curl, tar

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/docker/debian13-x86_64/install_rvm.sh, sources/cmake/.gitlab/ci/env_fedora44_ninja_instrumentation.sh, sources/cmake/.gitlab/ci/env_fedora44_ninja_valgrind.sh, sources/cmake/.gitlab/ci/env_macos_arm64_ninja_symlinked.sh, sources/cmake/.gitlab/ci/ninja-env.sh

## Risks
- Failure handling is intentionally strict; small environment drift can fail the whole job early instead of degrading gracefully.
- Behavior changes between branch, merge request, nightly, or scheduled contexts, which makes mis-scoped variables a common source of surprise.

## Test/Build Signals
- Includes an integrity-verification step, which is a strong setup signal before later stages run.

