# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_AUDIT.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_AUDIT.h`
Purpose: target info for `AUDIT` xt target. Important symbols: `XT_AUDIT_TYPE_*`, `struct xt_audit_info { __u8 type; }`. Integration role: tiny ABI mapping a rule to audit accept/drop/reject categories; risks/study notes: numeric type is the whole payload, so revision changes would require a new struct.
