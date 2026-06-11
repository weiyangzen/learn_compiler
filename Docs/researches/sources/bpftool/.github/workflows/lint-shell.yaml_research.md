# Research: sources/bpftool/.github/workflows/lint-shell.yaml

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpftool/.github/workflows/lint-shell.yaml`
Runs ShellCheck on `scripts/**` for PRs touching scripts/workflow and pushes to `main`. It is a narrow lint workflow with pinned checkout and shellcheck actions.

Study note: scope is intentionally limited to `./scripts`, so shell embedded in workflows/Dockerfile is not covered here.
