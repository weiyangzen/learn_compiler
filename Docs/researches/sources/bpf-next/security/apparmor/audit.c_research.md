# Research: sources/bpf-next/security/apparmor/audit.c

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/audit.c`
Purpose: central AppArmor audit formatting and dispatch, plus audit-rule integration with the kernel audit subsystem.

Important symbols/configuration: `audit_mode_names`, `aa_audit_type`, and `aa_class_names` define externally visible audit strings; `audit_pre()` emits common fields; `aa_audit()` maps `AUDIT_APPARMOR_AUTO` through profile modes (`complain`, `quiet`, `kill`) and may signal tasks on denial.

Dependencies/integration: depends on profile mode macros, label formatting, root namespace naming, `common_lsm_audit()`, and task signaling. Audit rule helpers parse AppArmor labels via `aa_label_parse()` and match with `aa_label_is_subset()`.

Risks: audit behavior is mode-dependent and can suppress logs (`AUDIT_QUIET*`) or convert denials to kills; audit-rule matching assumes rules are rooted in `root_ns`, so namespace semantics matter.

Study notes: read `aa_audit()` alongside `include/audit.h` and `policy.h` mode macros; the rule path is limited to `AUDIT_SUBJ_ROLE`.
