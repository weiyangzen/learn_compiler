# Research: sources/bpf-next/include/uapi/linux/audit.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/audit.h`
- Purpose: full Linux Audit UAPI: netlink message types, rule fields/operators, architecture encodings, status/features structs, and rule payload layout.
- Important symbols/configuration: large message-type ranges (`AUDIT_GET`, `AUDIT_SYSCALL`, `AUDIT_BPF`, integrity/anomaly types, etc.); filter classes/actions; field IDs and compare operators; architecture tags `AUDIT_ARCH_*`; status/feature structs (`audit_status`, `audit_features`, `audit_tty_status`); variable-length `struct audit_rule_data`.
- Dependencies/integration: netlink-driven interface between kernel audit subsystem and auditd/userspace tools; uses ELF machine IDs for syscall-arch tagging.
- Risks: extremely dense numeric namespace; rule semantics combine field IDs, operator bits, negation, syscall masks, and optional string blobs, making parser/serializer bugs likely; ABI spans kernel/userspace policy and event transport.
- Study notes: split the file into four concepts: message taxonomy, rule filtering model, arch tagging, and daemon status/features. `audit_rule_data` is the key structure.
