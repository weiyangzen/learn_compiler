# Research: sources/bcc/.github/workflows/publish-build-containers.yml

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/.github/workflows/publish-build-containers.yml`
- Purpose: workflow publishing BCC build containers to GHCR on schedule, on `master`, and on PRs touching `docker/build/**`.
- Important symbols/deps: matrix over Ubuntu/Fedora image definitions; delegates actual build/push logic to the local `build-container` composite action with `push: true`.
- Integration/risk/study: despite PR trigger presence, push is still guarded inside the action to avoid registry writes on PRs; scheduled runs keep cached CI environments fresh.
