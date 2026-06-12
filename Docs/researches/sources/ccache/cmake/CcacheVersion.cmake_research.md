# Research: sources/ccache/cmake/CcacheVersion.cmake

## Purpose
This module derives `CCACHE_VERSION` and `CCACHE_VERSION_ORIGIN` from archive metadata, GitHub Actions environment variables, or a local Git repository.

## Important APIs/Data Structures
- Output variables: `CCACHE_VERSION`, `CCACHE_VERSION_ORIGIN`.
- Internal helper macro: `git(...)`, which wraps `execute_process`.
- Key inputs: `$Format:%H %D$`, `GITHUB_REF`, `GITHUB_SHA`, `GITHUB_REF_NAME`, `.git`, and `git describe`.

## Control Flow
The script first checks whether `git archive` substitution populated `version_info`, then falls back to GitHub Actions refs, then to a local Git checkout. Each branch normalizes tagged builds and untagged builds differently, with final warning output if the version remains `unknown`.

## Dependencies
It depends on Git metadata or GitHub environment variables to produce stable versions. When in a Git checkout, it also depends on `find_package(Git)`.

## Integration Points
- Feeds packaging and generated version source files.
- Its origin-specific behavior is exercised by `ci/build-and-verify-source-package` and release jobs.

## Risks
Archive builds not produced by `git archive` are intentionally weakly supported and can degrade to `unknown`. Branch names and dirty-tree handling also flow directly into version strings, which affects release labeling and artifact reproducibility.

## Test/Build Signals
The module emits a `STATUS` line with the computed version and a warning when resolution fails. Successful downstream package naming is an implicit validation signal.
