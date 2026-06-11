# Research: sources/bpftrace/.github/workflows/clang-tidy.yml

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/.github/workflows/clang-tidy.yml`
- Purpose: Runs C++ clang-tidy analysis on pull requests.
- Important symbols/configuration: Calls `./scripts/clang_tidy.sh`.
- Dependencies/integration: Nix environment plus cache actions.
- Risks and study notes: Separate from normal CI, so lint failures are isolated.
