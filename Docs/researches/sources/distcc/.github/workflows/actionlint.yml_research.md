# Research: sources/distcc/.github/workflows/actionlint.yml

## Purpose
This GitHub Actions workflow lint-checks workflow YAML files themselves, preventing syntax or expression regressions in CI definitions.

## Important APIs/Data Structures
- Triggers on `pull_request` and pushes to `main`, scoped to `.github/workflows/*.yml`.
- Job `action-lint` runs on `ubuntu-latest` with `contents: read` and `pull-requests: write`.
- Steps use `actions/checkout@v4`, download `actionlint`, then lint all workflow files except `release.yml`.

## Control Flow
On relevant workflow-file changes, GitHub starts the single `action-lint` job. The job checks out the repo, downloads the linter script from `rhysd/actionlint`, and executes `./actionlint` against the discovered workflow files, excluding `release.yml` because it may be generated later.

## Dependencies
- GitHub Actions runtime.
- `curl`, `bash`, `find`, and the remote `download-actionlint.bash` installer.
- `actions/checkout@v4`.

## Integration Points
- Guards other CI workflows by validating the files that define them.
- The exclusion of `release.yml` implies coordination with an external generation process such as `cargo-dist`.

## Risks
- Downloading the linter at runtime adds an external network dependency.
- If GitHub changes hosted image tooling or the remote installer path changes, linting fails before evaluating workflow content.

## Test/Build Signals
The workflow itself is a build signal for repository automation health. Passing means workflow YAML is parseable and acceptable to `actionlint`; failing blocks CI on workflow-definition regressions.
