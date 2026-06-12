# Research: sources/ccache/.github/ISSUE_TEMPLATE/config.yml

## Purpose
This file configures the repository-wide GitHub issue-template front door for ccache by steering support-oriented traffic toward GitHub Discussions instead of the issue tracker.

## Important APIs/Data Structures
- The only top-level structure is `contact_links`, a GitHub issue-template configuration array.
- Each entry has `name`, `url`, and `about`, which GitHub renders as an alternate help destination.

## Control Flow
- When a user opens the issue creation UI, GitHub reads this file and presents the configured contact link alongside or ahead of issue forms.
- In this case, users with questions or support requests are directed to the discussions URL rather than filing a problem report.

## Dependencies
- Depends on GitHub's issue template configuration schema.
- Integrates with repository UI behavior, not with ccache build or runtime logic.

## Integration Points
- Works in tandem with the actual issue form definitions under `.github/ISSUE_TEMPLATE/`, helping separate support traffic from bug reports.
- The discussions URL is effectively an external dependency for user routing.

## Risks
- A stale or incorrect discussions URL would misroute users.
- Because the file is small, accidental deletion or malformed YAML would immediately degrade the issue creation UX.

## Test/Build Signals
- There is no build signal; correctness is visible in GitHub's issue creation page showing the support/discussion link.
- The file's minimal surface makes schema validation by GitHub the main operational safeguard.
