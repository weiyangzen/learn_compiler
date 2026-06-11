# Research: sources/bpf-next/security/lsm_audit.c

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/lsm_audit.c`
Purpose: generic LSM audit-data formatting helpers shared across LSMs. Important symbols: `ipv4_skb_to_auditdata()`, `ipv6_skb_to_auditdata()`, `audit_log_lsm_data()`, `dump_common_audit_data()`, and `common_lsm_audit()`. Dependencies: audit, networking, socket, path, task, and security headers. Integration role: Landlock audit code relies on `audit_log_lsm_data()` to print path/task/net/file payloads consistently with other LSMs. Risks/study notes: the switch over `common_audit_data.type` is extensive and assumes the union stays small enough for stack constraints via `BUILD_BUG_ON(sizeof(a->u) > sizeof(void *)*2)`.
