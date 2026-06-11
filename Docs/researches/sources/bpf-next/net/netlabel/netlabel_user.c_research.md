# Research: sources/bpf-next/net/netlabel/netlabel_user.c

Source group: `group-004117-5f127be64d0f`
Grouped report: `Docs/researches/groups/group-004117-5f127be64d0f_research.md`

## `sources/bpf-next/net/netlabel/netlabel_user.c`
- Purpose: top-level Generic Netlink registration glue for NetLabel families plus shared audit-buffer setup.
- Important symbols: `netlbl_netlink_init()`, which registers management, CIPSOv4, CALIPSO, then unlabeled families; `netlbl_audit_start_common()`, which formats common audit fields.
- Dependencies: management/unlabeled/CIPSO/CALIPSO family init functions, audit subsystem, LSM subject-context helpers.
- Integration role: one small bootstrap point used during NetLabel initialization, and one shared audit utility used across subsystem components.
- Risks: family registration is sequential and aborts on first failure; there is no rollback in this file.
- Study notes: audit messages always include `auid`, `ses`, and subject context when auditing is enabled.
