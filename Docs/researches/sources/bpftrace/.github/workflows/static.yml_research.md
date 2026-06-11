# Research: sources/bpftrace/.github/workflows/static.yml

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/.github/workflows/static.yml`
- Purpose: Runs static build workflow on push and PR.
- Important symbols/configuration: Simple checkout + `./.github/include/static.sh`.
- Dependencies/integration: Delegates all logic to the helper script.
- Risks and study notes: Minimal workflow surface; failures likely come from Docker/static-link environment.
