# Research: sources/flex/.github/workflows/nightly.yml

## Purpose
This workflow builds nightly flex artifacts and uploads them to a `nightlies` GitHub release, but only when the repository has changed within the last two days. It is release automation rather than ordinary CI.

## Important APIs/data structures
- Triggers on a daily cron and manual `workflow_dispatch`.
- Uses step outputs `slug`, `needed`, and derived nightly `version`.
- Generates and uploads source archives plus built release artifacts.

## Control flow
- Checks the timestamp of the latest commit and skips work when the branch is inactive.
- Rewrites the version in `configure.ac` to append a commit/date slug.
- Regenerates `ChangeLog`, runs bootstrap/build/distcheck, creates source archives, then uploads artifacts to the `nightlies` release via `gh release upload`.

## Dependencies
- Depends on git history, GitHub token permissions, `gh`, and the same apt-packaged build prerequisites as main CI.
- Depends on version parsing and replacement logic matching the `AC_INIT` line in `configure.ac`.

## Integration points
- Couples directly to `configure.ac`, `autogen.sh`, build rules, and `tools/git2cl`.
- Produces artifacts intended for downstream nightly consumers.

## Risks
- The sed expression that rewrites `AC_INIT` is format-sensitive.
- Time-based skip logic assumes commit date parsing works consistently in the runner locale.
- Upload step depends on a preexisting `nightlies` release.

## Test/build signals
- Running `make distcheck` before publishing is a strong release-quality gate.
- The workflow’s conditional skip logic shows maintainers want current nightlies without wasting CI capacity on stale branches.
