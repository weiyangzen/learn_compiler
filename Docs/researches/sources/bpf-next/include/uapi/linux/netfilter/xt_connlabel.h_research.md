# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_connlabel.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_connlabel.h`
Purpose: match/target payload for conntrack labels. Important symbols: `XT_CONNLABEL_MAXBIT`, option bits `INVERT` and `SET`, `xt_connlabel_mtinfo`. Integration role: tests or sets a specific connlabel bit on conntrack entries; risks/study notes: max label bit is fixed by ABI.
