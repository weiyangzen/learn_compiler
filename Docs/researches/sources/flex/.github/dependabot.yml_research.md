# Research: sources/flex/.github/dependabot.yml

## Purpose
This GitHub configuration enables automated dependency-update PRs for GitHub Actions workflow references in the flex repository. It is repository-maintenance metadata rather than build logic.

## Important APIs/data structures
- Top-level `version: 2` selects Dependabot v2 syntax.
- Single `updates` entry targets `package-ecosystem: "github-actions"` in repository root `/`.
- A `groups.github-actions.patterns: ["*"]` block groups all action updates together.

## Control flow
- GitHub scans workflow files under the repository.
- On a weekly schedule, Dependabot proposes updates for referenced GitHub Actions versions.
- Grouping means multiple action bumps are consolidated into one update stream instead of many small PRs.

## Dependencies
- Depends on GitHub’s Dependabot service and the repository’s workflow files.

## Integration points
- Directly affects the pinned `uses:` versions in `build.yml`, `codeql-analysis.yml`, and `nightly.yml`.
- Helps keep CI infrastructure current without touching project source code.

## Risks
- Grouping all action updates together can make a single PR larger and slightly harder to bisect.
- It only covers GitHub Actions, not Autotools, system packages, or vendored macros.

## Test/build signals
- Weekly cadence suggests maintainers want regular but not noisy CI dependency maintenance.
- Root-directory targeting is consistent with workflow files living under `.github/workflows/`.
