# Research: sources/gcc/.forgejo/workflows/format-checks.yaml

## Purpose
This Forgejo workflow enforces patch-series style and changelog validation on pull requests. It runs lightweight repository-quality checks rather than full compiler builds.

## Important APIs/Data Structures
The workflow defines one `format-checks` job with step outputs `styleresult` and `verifyresult`. The important external tools are `contrib/check_GNU_style.py` and `contrib/gcc-changelog/git_check_commit.py`, both driven over the pull request commit range.

## Control Flow
For pull request open, synchronize, and reopen events, the job installs dependencies, checks out repository history with `fetch-depth: 100`, fetches the base branch, iterates each commit in `${FORGEJO_BASE_REF}..${FORGEJO_SHA}` through the GNU style checker, runs the changelog verifier on the same range, writes pass markers to `$FORGEJO_OUTPUT`, and finally asserts both outputs equal `pass`.

## Dependencies
It depends on the Forgejo runner, `apt-get`, Node.js, Git, Python 3, and Python packages required by the helper scripts. It also assumes the commit range fetch depth is sufficient for the pull request series.

## Integration Points
This workflow integrates repository contribution policy directly into PR automation. It binds commit history, in-tree contributor scripts, and Forgejo's output-passing mechanism into a gating job.

## Risks
Because the checks operate on commit ranges, shallow fetch issues or rebased histories can produce false negatives. Both checking steps use `continue-on-error: true`, so the final result depends entirely on output markers being set correctly.

## Test/Build Signals
Success is a passing final-result step after both style and changelog verification set their outputs to `pass`. Failures point to formatting violations, changelog issues, or range-resolution problems.
