# Research: sources/flex/.github/workflows/codeql-analysis.yml

## Purpose
This workflow runs GitHub CodeQL static analysis for the flex C/C++ codebase. Its main role is security and quality scanning rather than functional build verification.

## Important APIs/data structures
- Triggers on pushes, pull requests to `master`, plus a weekly cron schedule.
- Matrix includes one language entry: `c-cpp` with `build-mode: autobuild`.
- Permissions grant `security-events: write` plus read access needed for checkout and package retrieval.

## Control flow
- Checks out the repository, installs required build prerequisites, initializes CodeQL, and runs the analysis action.
- The weekly scheduled run provides background scanning even without code churn.
- Autobuild lets CodeQL infer how to build the project rather than using custom steps.

## Dependencies
- Depends on `actions/checkout` and `github/codeql-action`.
- Depends on system packages like Autoconf, gettext, Bison, and TeX tools because autobuild may need the full toolchain.

## Integration points
- Scans the same Autotools-based project built by the main CI workflow.
- Security results feed back into GitHub’s code-scanning UI.

## Risks
- Autobuild can miss unusual bootstrap steps on some projects; the explicit apt install helps but does not eliminate that risk.
- CodeQL coverage is only as good as the inferred build graph and selected language matrix.

## Test/build signals
- A dedicated security workflow alongside ordinary CI indicates maintainers care about static-analysis regressions separately from test failures.
- The weekly Friday schedule provides continuous background assurance.
