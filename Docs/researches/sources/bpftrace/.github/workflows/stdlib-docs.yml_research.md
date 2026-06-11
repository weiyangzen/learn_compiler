# Research: sources/bpftrace/.github/workflows/stdlib-docs.yml

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/.github/workflows/stdlib-docs.yml`
- Purpose: Ensures generated stdlib docs stay in sync with source `.bt` files/scripts.
- Important symbols/configuration: Trigger path filters, `./scripts/generate_stdlib_docs.py`, `git diff --exit-code docs/stdlib.md`.
- Dependencies/integration: Python setup only; no Nix.
- Risks and study notes: Fails if generated docs were not committed; message explicitly documents the remediation command.
