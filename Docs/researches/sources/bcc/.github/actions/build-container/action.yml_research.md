# Research: sources/bcc/.github/actions/build-container/action.yml

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/.github/actions/build-container/action.yml`
- Purpose: composite GitHub Action that builds a BCC CI container and optionally pushes it.
- Important symbols/deps: inputs define distro/version/nickname/LLVM versions/registry/password/push; uses `docker/login-action@v2` and `docker/build-push-action@v3`; tags images as `${registry}/${repository}:${distro}-${version}`.
- Integration/risk/study: centralizes container build behavior reused by workflows; note that `push` checks compare against string `'true'`, so callers depend on GitHub Actions boolean/string coercion.
