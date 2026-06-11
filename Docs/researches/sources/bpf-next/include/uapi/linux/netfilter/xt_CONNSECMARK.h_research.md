# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_CONNSECMARK.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_CONNSECMARK.h`
Purpose: target info for copying/restoring security marks between packet and conntrack state. Important symbols: `CONNSECMARK_SAVE`, `CONNSECMARK_RESTORE`, `struct xt_connsecmark_target_info`. Integration role: one-byte mode selector for SELinux/LSM-related workflows; risks/study notes: only two modes are defined.
