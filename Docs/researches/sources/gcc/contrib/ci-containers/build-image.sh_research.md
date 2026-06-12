# Research: sources/gcc/contrib/ci-containers/build-image.sh

## Purpose
Builds a container image with `buildah` from a directory containing a `Containerfile`, applying a tag and optionally a reproducible creation timestamp via `SOURCE_DATE_EPOCH`.

## Important APIs/data structures
- CLI options: `-d/--dir`, `-t/--tag`, `-e/--epoch`, `-h/--help`, and pass-through args after `--`.
- Local variables: `DIR`, `TAG`, `EXTRA_ARGS`, derived `CONTAINER` and `IMAGE_TAG`.
- Environment variable export `SOURCE_DATE_EPOCH`.

## Control flow
The script parses options in a `while` loop, validates required directory and tag inputs, checks that `${DIR}/Containerfile` exists, and derives an image name of the form `<basename(dir)>:<tag>`. If no epoch is supplied, it computes one from the latest Git commit timestamp in the script directory.

It then exports `SOURCE_DATE_EPOCH` and invokes `buildah build` with the selected containerfile, image tag, forwarded extra arguments, and build context directory.

## Dependencies
- Bash with `set -euo pipefail`.
- External `buildah` binary.
- Git when `--epoch` is omitted.

## Integration points
- Used in GCC CI container workflows under `contrib/ci-containers`.
- Provides reproducible-build metadata through `SOURCE_DATE_EPOCH`.
- Extra arguments allow callers to inject buildah-specific flags without editing the script.

## Risks
- Timestamp derivation depends on being run from within a Git checkout where `git log -1` succeeds.
- It names the image from the directory basename rather than the full path, which can collide across similarly named directories.
- No explicit validation of the epoch value beyond shell non-emptiness.

## Test/build signals
- A successful run ends with a completed `buildah build`.
- Help text documents expected usage and is the first validation signal for argument parsing.
- Fail-fast option validation makes missing `Containerfile`, missing tag, or unknown options obvious immediately.
