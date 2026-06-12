# Research: sources/ccache/ci/build-and-verify-source-package

## Purpose
This script verifies that a source archive produced by `git archive` is sufficient to configure, build, and test ccache outside a Git checkout.

## Important APIs/Data Structures
- Environment behavior: it explicitly unsets `CI` to force user-build behavior.
- External tools: `git archive`, `tar`, `cmake`, `ninja`, `ctest`, `mktemp`, `getconf`.
- Temporary archive root: `ccache/` prefix inside the generated tarball.

## Control Flow
It creates a temporary directory, archives `HEAD`, extracts it, configures a fresh `build` directory with Ninja, builds verbosely, derives job count from the host, and runs `ctest`.

## Dependencies
It requires Git availability, a source tree with exportable metadata, and build logic that does not require an in-repo `.git` directory.

## Integration Points
- Directly exercises version and build-mode logic that distinguishes archive builds from Git builds.
- Validates that generated archives include enough CMake inputs and vendored material for standalone compilation.

## Risks
If archive substitution or version derivation relies on missing Git metadata, this script exposes it immediately. Unsetting `CI` also means behavior can diverge from normal CI defaults, which is intentional but worth noting.

## Test/Build Signals
Successful `git archive`, `ninja -v`, and `ctest --output-on-failure` indicate the source distribution is self-contained and buildable.
