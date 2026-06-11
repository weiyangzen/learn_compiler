# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_connmark.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_connmark.h`
Purpose: real connmark target/match ABI. Important symbols: target modes `SET/SAVE/RESTORE`, shift directions, `xt_connmark_tginfo1/2`, `xt_connmark_mtinfo1`. Integration role: copies/transforms marks between packet and conntrack state; risks/study notes: revision 2 added shift semantics without changing basic mark/mask fields.
