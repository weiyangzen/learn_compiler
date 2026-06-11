# Research: sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_nflog.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_nflog.h`
Purpose: bridge NFLOG watcher payload. Important symbols: prefix size, default group/threshold, `ebt_nflog_info`. Integration role: L2 equivalent of xt NFLOG; risks/study notes: `EBT_NFLOG_MASK` is currently zero, so flags field is effectively reserved.
