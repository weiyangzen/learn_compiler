# Research: sources/ccache/ci/generate-release-notes

## Purpose
This Bash script emits Markdown bullet points for release assets and validates that each expected artifact and its `.minisig` signature exist in `release/`.

## Important APIs/Data Structures
- Inputs: a tag-like argument such as `vX.Y.Z`.
- Arrays: `source_extensions`, `linux_bin_extensions`, `linux_archs`, `windows_archs`.
- Helper function: `add(descr, file)` prints Markdown and updates a nonzero `retcode` when files are missing.

## Control Flow
The script normalizes the version, derives download URLs, changes into `release/`, iterates over expected source and binary artifact names, prints Markdown entries, then appends manual and release-notes links before exiting with accumulated status.

## Dependencies
It depends on a populated `release/` directory and on a signing flow that produces `.minisig` files for every release asset.

## Integration Points
- Designed to run after `ci/prepare-release`.
- The generated Markdown matches GitHub Releases formatting and ccache website URL conventions.

## Risks
Expected artifact matrices are hard-coded. Adding or removing architectures requires updating this script or release notes will be wrong or fail validation.

## Test/Build Signals
Its exit code is the key signal: `0` means every expected file and signature was found. The generated Markdown text is the human-consumable output.
