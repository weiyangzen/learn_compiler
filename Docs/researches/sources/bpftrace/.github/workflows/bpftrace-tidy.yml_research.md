# Research: sources/bpftrace/.github/workflows/bpftrace-tidy.yml

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/.github/workflows/bpftrace-tidy.yml`
- Purpose: Runs repo formatter checks for `.bt` files on pull requests.
- Important symbols/configuration: Calls `./scripts/bpftrace_tidy.sh`.
- Dependencies/integration: Nix-based environment setup.
- Risks and study notes: PR-only; no auto-fix in workflow.
