# Research: sources/bpftool/.github/workflows/lint-commits.yaml

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpftool/.github/workflows/lint-commits.yaml`
PR-only workflow that enforces commit subject conventions. It fetches PR base/head through GitHub API, then scans `git log` and allows either `ci:`/`mirror:` prefixes or a special sync window delimited by exact start/end marker subjects.

Its integration role is repository hygiene around mirrored kernel-sync history. Risks: correctness depends on GitHub API availability, exact marker strings, and shell parsing; a typo in sync markers or unusual commit history shape will fail CI.
