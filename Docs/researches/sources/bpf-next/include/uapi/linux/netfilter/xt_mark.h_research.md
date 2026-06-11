# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_mark.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_mark.h`
Purpose: real packet mark match/target ABI. Important symbols: `xt_mark_tginfo2`, `xt_mark_mtinfo1`. Integration role: set packet mark or match mark/mask combinations; risks/study notes: mask semantics are critical for compatibility with policy routing rules.
