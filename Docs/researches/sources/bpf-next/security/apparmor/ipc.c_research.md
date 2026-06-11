# Research: sources/bpf-next/security/apparmor/ipc.c

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/ipc.c`
Purpose: signal IPC mediation and auditing between labels.

Important symbols/configuration: `map_signal_num()` normalizes kernel signals into AppArmor’s internal namespace; `audit_signal_cb()` formats signal audits; `profile_signal_perm()` evaluates signal policy via `AA_CLASS_SIGNAL`; `aa_may_signal()` cross-checks sender write permission and target read permission.

Dependencies/integration: uses signal name tables, label matching, `aa_check_perms()`, and the `xcheck_labels` macro to enforce bilateral policy.

Risks: bilateral mediation means success requires both perspectives to allow the operation; realtime and unmapped signal handling must stay consistent with the static tables.

Study notes: signal mediation is label-to-label, not path-based, and uses DFA label matching rather than simple bitmaps.
