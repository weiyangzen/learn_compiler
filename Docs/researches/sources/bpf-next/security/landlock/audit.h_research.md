# Research: sources/bpf-next/security/landlock/audit.h

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/audit.h`
Purpose: declares the Landlock audit request model and audit entry points, with compile-time elision when `CONFIG_AUDIT` is off. Important symbols: `enum landlock_request_type` and `struct landlock_request`, which bundle request type, generic LSM audit payload, layer info, access mask, optional layer-mask pointer, and compressed deny masks. Dependencies: `linux/audit.h`, `linux/lsm_audit.h`, `access.h`, and `cred.h`. Integration role: thin ABI between enforcement sites and `audit.c`. Risks/study notes: comments explicitly warn that this type should only feed `landlock_log_denial()` so non-audit builds can optimize it away.
