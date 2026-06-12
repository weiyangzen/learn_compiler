# Research: sources/cargo/.github/ISSUE_TEMPLATE/feature_request.yml

## Purpose
This issue form standardizes how contributors propose Cargo enhancements. It distinguishes small actionable feature requests from larger design discussions that should move to Internals or Zulip first.

## Important APIs/Data Structures
- Top-level issue-form fields: `name`, `description`, `labels`, and `body`.
- Body items define three main structured inputs: `problem`, `solution`, and `notes`.
- Required validation is applied to `problem`, ensuring every request states a concrete use case.

## Control Flow
- GitHub renders the markdown preamble first to set submission guidance.
- The user must explain the problem before optionally proposing a solution.
- Submitted issues are auto-labeled `C-feature-request` and `S-triage`, feeding the triage pipeline.

## Dependencies
- Depends on GitHub issue forms supporting `textarea`, `markdown`, and validation blocks.
- References Rust Internals and Rust Zulip as external discussion channels.

## Integration Points
- Complements `config.yml` by handling the "stay on tracker" case for product ideas.
- Auto-labels align the issue with Cargo's categorization and triage dashboards.

## Risks
- If the guidance for "small" versus "big" ideas drifts from team practice, contributors may file the wrong kind of request.
- Lack of required structure for `solution` and `notes` means issue quality still depends on submitter discipline.

## Test/Build Signals
- No code build impact.
- Operational signal is whether new feature issues arrive pre-labeled and with enough problem context for maintainers to evaluate them quickly.
