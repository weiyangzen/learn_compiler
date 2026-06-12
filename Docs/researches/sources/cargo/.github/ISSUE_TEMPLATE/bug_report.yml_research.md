# Research: sources/cargo/.github/ISSUE_TEMPLATE/bug_report.yml

Purpose
- Defines a GitHub issue form for cargo bug reports, standardizing triage labels and prompting reporters for the information maintainers want first.

Important APIs/Data Structures
- YAML top-level keys `name`, `description`, `labels`, and `body`.
- The form body contains a markdown intro plus textarea fields `problem`, `steps`, `possible-solutions`, `notes`, and `version`.

Control Flow
- GitHub renders the form in the repository issue UI, enforces the `problem` field as required, and applies labels `C-bug` and `S-triage` automatically when a report is submitted.
- The `version` field explicitly asks users to paste `cargo version --verbose`.

Dependencies
- Depends on GitHub issue forms support and the repository's label taxonomy.

Integration Points
- Feeds maintainer triage by ensuring new bug issues arrive with structured reproduction steps, context, and version data.
- Lives outside the Bison sources in this work item, so it represents repository-maintenance infrastructure rather than compiler/runtime logic.

Risks
- Form quality depends on GitHub's schema and UI behavior; schema changes could invalidate fields.
- No environment capture beyond `cargo version --verbose` is required, so some bug reports may still arrive under-specified.

Test/Build Signals
- There is no compile/build signal; the practical signal is whether GitHub renders the form correctly and applies the expected labels.
- Manual repository UI checks are the likely validation path.
