# Research: sources/ccache/.github/workflows/codeql-analysis.yaml

## Purpose
This file defines ccache's dedicated CodeQL security-and-quality scanning workflow for C++. It builds the project in a reduced mode suitable for static analysis and uploads SARIF results to GitHub code scanning.

## Important APIs/Data Structures
- Triggers cover all pushes, all pull requests except documentation-only changes, and a weekly cron schedule.
- The single `analyze` job sets fine-grained permissions for checkout and SARIF upload.
- Key steps are checkout with shallow history, dependency installation, `github/codeql-action/init`, a constrained build via `ci/build`, and `github/codeql-action/analyze`.
- Build-time control variables `RUN_TESTS=none`, `CMAKE_GENERATOR=Ninja`, and `EXTRA_CMAKE_BUILD_FLAGS=--target ccache` minimize unnecessary work during analysis.

## Control Flow
- GitHub starts the workflow for push, PR, or scheduled events.
- The job checks out enough history for PR head resolution, installs required native dependencies, initializes CodeQL for `cpp`, performs a lightweight build to produce analyzable compilation data, then runs the analysis upload step.
- PRs that only touch docs or shell/markdown files are excluded to save scanning time.

## Dependencies
- Depends on official GitHub CodeQL actions and Ubuntu packages like ninja, elfutils, zstd, pkg-config, and hiredis dev headers.
- Reuses the repository's `ci/build` script and CMake-based build graph.

## Integration Points
- Integrates with GitHub code scanning dashboards and SARIF ingestion.
- Shares build logic with the main CI workflow but intentionally narrows the target to the `ccache` executable and disables tests.

## Risks
- Static-analysis quality depends on the build step remaining representative; if `ci/build` changes or the chosen target omits relevant code paths, scan coverage may degrade.
- Action version drift or GitHub permission changes can silently affect result upload.
- The path-ignore list for PRs reduces cost but may miss security-relevant build/config changes if patterns become too broad.

## Test/Build Signals
- The presence of weekly scheduled scans gives a background security signal even when development activity is low.
- Successful SARIF upload is the primary operational signal; there is no release artifact from this workflow.
- The reduced build mode is a useful signal that the project can at least compile far enough for static analysis in a clean environment.
