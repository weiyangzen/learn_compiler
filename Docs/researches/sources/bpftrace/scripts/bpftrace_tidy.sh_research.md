# Research: sources/bpftrace/scripts/bpftrace_tidy.sh

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/scripts/bpftrace_tidy.sh`
- Purpose: Builds bpftrace and runs `bpftrace --fmt` over all `.bt` files in `src`, `tests`, and `tools`.
- Important symbols/configuration: `BUILD_DIR=build-bpftrace-tidy`, `run()` wrapper via `nix develop`, `find ... -exec "$BUILD_DIR/src/bpftrace" --fmt`.
- Dependencies/integration: Used by the tidy workflow.
- Risks and study notes: Script rewrites files in place; despite a `FIX=` variable, there is no no-op/check-only mode.
