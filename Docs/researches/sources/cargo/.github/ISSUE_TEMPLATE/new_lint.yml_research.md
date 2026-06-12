# Research: sources/cargo/.github/ISSUE_TEMPLATE/new_lint.yml

## Purpose
This form captures proposals for new Cargo lints with enough structure to judge usefulness, tradeoffs, and triggering examples. It is tailored to configuration-style diagnostics rather than general feature requests.

## Important APIs/Data Structures
- Structured fields: `what`, `advantage`, `drawbacks`, and `example`.
- `example` is required and prefilled with a TOML before/after skeleton so reports include a concrete trigger and rewrite.
- Auto-labels are `A-new-lint` and `S-triage`.

## Control Flow
- GitHub shows a short thank-you preamble.
- The submitter explains the lint behavior, then the benefit and possible downsides.
- The form requires an illustrative example before submission, ensuring reviewers can reason about false positives and desired diagnostics.

## Dependencies
- Depends on GitHub issue forms.
- Assumes lint ideas can be expressed through TOML examples, matching Cargo's configuration-oriented domain.

## Integration Points
- Routes lint proposals into a distinct label space from generic features.
- Supplies maintainers with structured rationale that can later map to implementation or design tracking issues.

## Risks
- Example placeholders may bias reporters toward simplistic cases that do not expose edge conditions.
- The form does not ask about migration cost or edition compatibility explicitly, which may matter for lint design.

## Test/Build Signals
- No build effect.
- Success signal is the presence of reproducible examples and consistently applied `A-new-lint` labels on intake.
