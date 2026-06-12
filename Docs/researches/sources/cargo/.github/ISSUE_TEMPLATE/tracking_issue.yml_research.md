# Research: sources/cargo/.github/ISSUE_TEMPLATE/tracking_issue.yml

## Purpose
This issue form creates a consistent template for feature tracking issues after a Cargo RFC or feature has already been accepted. It acts as a hub for implementation, unresolved design work, and future extension notes.

## Important APIs/Data Structures
- Top-level metadata includes a default `title` pattern and `C-tracking-issue` label.
- Required `summary` field is pre-seeded with RFC, original issue, implementation PR, and documentation placeholders.
- Optional sections record `unresolved`, `future`, and an `about` notice that explains tracking-issue expectations.

## Control Flow
- The opening markdown warns against filing tracking issues prematurely.
- The user fills the summary with acceptance and implementation references.
- The final notice is meant to be kept in the issue body to shape later discussion and keep the thread focused on progress tracking rather than broad debate.

## Dependencies
- Depends on GitHub issue forms and Cargo's labeling conventions.
- Assumes linked RFCs, implementation PRs, and unstable documentation pages exist or will exist.

## Integration Points
- Connects accepted design work to implementation and docs through standardized references.
- Provides a home issue that other bugs or sub-issues can link back to during stabilization work.

## Risks
- If reporters remove the notice block, discussion discipline can erode and the issue can become a general forum.
- The template does not enforce link validity, so stale placeholders can survive if maintainers do not clean them up.

## Test/Build Signals
- No direct build impact.
- Process signal is whether accepted features have a central issue with linked RFC, implementation, and documentation breadcrumbs.
