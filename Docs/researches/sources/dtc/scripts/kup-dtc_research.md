# Research: sources/dtc/scripts/kup-dtc

## Purpose
`kup-dtc` is a release-publishing helper that creates signed tar archives from version tags and uploads them to the configured remote location.

## Important APIs/Data Structures
- Constants `REMOTE_GIT` and `REMOTE_PATH` define the publication destination.
- `kup_one()` encapsulates the per-version release flow.
- The script uses `git archive`, `gpg --detach-sign`, `gpg --verify`, and `kup put`.

## Control Flow
With `set -e` enabled, the script iterates over each version argument, prefixes it with `v` to form the expected Git tag, archives the tagged tree with a release-directory prefix, creates an armored detached signature, verifies the signature locally, and uploads the signed tarball with `kup`.

## Dependencies
It depends on a Git checkout containing the expected tags, a working GPG setup, the external `kup` tool, and permissions to publish to the configured remote endpoint.

## Integration Points
This is part of the release workflow rather than the build itself. It complements metadata files like the SBOM template and the versioning infrastructure in Meson.

## Risks
The script assumes a specific tag naming convention (`v<version>`) and specific remote infrastructure. Any failure in signing or upload aborts the whole run because of `set -e`, which is usually desirable for releases but means no partial retry handling exists inside the script.

## Test/Build Signals
The useful signal is a successful dry run or actual release run that produces a tarball, valid signature, and remote upload. There is no compile-time validation.
