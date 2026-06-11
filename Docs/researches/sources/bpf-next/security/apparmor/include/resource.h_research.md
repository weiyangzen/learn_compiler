# Research: sources/bpf-next/security/apparmor/include/resource.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/resource.h`
Purpose: rlimit mediation data structures and APIs.

Important symbols/configuration: `struct aa_rlimit`, exported `aa_sfs_entry_rlimit[]`, `aa_task_setrlimit()`, and transition helper `__aa_transition_rlimits()`.

Dependencies/integration: rulesets embed `aa_rlimit`; feature tree exposes rlimit capability support.

Risks: only selected hard limits in `mask` are enforced, so unset entries are intentionally ignored.

Study notes: free helper is a no-op, indicating straightforward ownership.
