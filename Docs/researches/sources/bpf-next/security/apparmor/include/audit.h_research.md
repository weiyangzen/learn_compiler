# Research: sources/bpf-next/security/apparmor/include/audit.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/audit.h`
Purpose: AppArmor audit API, event schema, operation-name constants, and mode/type enums.

Important symbols/configuration: `enum audit_mode`, `enum audit_type`, `DEFINE_AUDIT_DATA`, and the large `struct apparmor_audit_data` union that carries per-subsystem fields.

Dependencies/integration: all mediators populate this structure before calling `aa_audit()`/`aa_audit_msg()`.

Risks: the union-heavy payload means field interpretation depends on `common.type`/operation discipline; mode handling (`complain_error`, `AUDIT_NOQUIET`, `AUDIT_ALL`) is spread between callers and `aa_audit()`.

Study notes: the operation string constants are the canonical audit op names across the subsystem.
