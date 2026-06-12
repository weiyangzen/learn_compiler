# Research: sources/ccache/.github/ISSUE_TEMPLATE/problem_report.yml

## Purpose
This file defines ccache's structured GitHub issue form for bug reports and incompatibility reports. Its goal is to force reporters to provide reproducible, environment-rich information that maintainers can act on quickly.

## Important APIs/Data Structures
- Top-level keys `name`, `description`, and `body` follow GitHub issue-form schema.
- `body` is an ordered list of form elements including `markdown`, `textarea`, `input`, and `dropdown`.
- Each interactive field has stable `id` values such as `description`, `reproduce-behavior`, `ccache-version`, `os`, and `logs`.
- `validations.required` marks mandatory fields, while `render: shell` tells GitHub to format logs as shell blocks.

## Control Flow
- GitHub renders the introductory markdown first, nudging uncertain users toward the support discussion forum.
- The form then collects the problem statement, reproduction steps, actual/expected behavior, ccache version, optional configuration, OS, optional environment details, and optional debug/log output.
- Required validation prevents submission until the core diagnostic fields are filled in.

## Dependencies
- Depends on GitHub issue forms YAML schema.
- Integrates with repository issue intake, triage quality, and any later automation that keys off field IDs in submitted issue bodies.

## Integration Points
- Complements `config.yml` by handling users who do need to file a real issue.
- The selected fields align with ccache debugging practices, especially the request for log mode or debug mode output.

## Risks
- If required fields are too strict, users may provide low-quality placeholder text just to submit; if too loose, maintainers lose triage quality.
- Changes to field IDs can disrupt downstream automation or maintainer habits that rely on consistent issue formatting.
- External documentation links in field descriptions can go stale.

## Test/Build Signals
- Operational signal is the quality and consistency of submitted GitHub issues.
- GitHub schema validation is the only direct validation mechanism; there is no repository-side build step tied to this file.
