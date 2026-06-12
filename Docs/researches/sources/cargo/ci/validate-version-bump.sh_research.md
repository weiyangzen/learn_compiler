# Research: sources/cargo/ci/validate-version-bump.sh

## Purpose
This script checks whether a pull request needs a Cargo crate version bump by comparing a base revision and head revision through the repository's `cargo bump-check` tooling.

## Important APIs/Data Structures
- Shell safety: `set -euo pipefail`.
- Inputs are environment variables `BASE_SHA` and `HEAD_SHA`.
- Uses `git rev-parse` to normalize revision identifiers.
- Invokes `cargo bump-check --github --base-rev ... --head-rev ...`.

## Control Flow
- Resolves the base SHA, defaulting to `HEAD~1` when `BASE_SHA` is missing, which is intended for merge-queue commits.
- Resolves the head SHA, defaulting to `HEAD`.
- Prints both revisions for log clarity.
- Runs `cargo bump-check --help` inside a grouped GitHub Actions log block to ensure the xtask builds and is visible in logs.
- Executes the real bump check against the chosen revisions.

## Dependencies
- Depends on git history being available locally; the workflow therefore checks out with `fetch-depth: 0`.
- Depends on the repository's `cargo bump-check` subcommand implementation.

## Integration Points
- Called by the `check-version-bump` job in `main.yml`.
- Works with an earlier workflow step that downloads `cargo-semver-checks`, implying the xtask may leverage that tool.

## Risks
- Revision inference for merge-queue scenarios is heuristic and may be wrong in unusual history shapes.
- The script does not decide the bump kind itself; it delegates all policy to `cargo bump-check`.

## Test/Build Signals
- Success means the current change set satisfies Cargo's version-bump policy.
- Log output includes normalized base and head revisions, which is useful when diagnosing false positives.
