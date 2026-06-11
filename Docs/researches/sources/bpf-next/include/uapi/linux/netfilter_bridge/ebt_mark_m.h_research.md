# Research: sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_mark_m.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_mark_m.h`
Purpose: bridge mark match payload. Important symbols: `EBT_MARK_AND/OR`, `ebt_mark_m_info`, watcher name macro. Integration role: matches frame mark using AND/OR-style semantics; risks/study notes: uses `unsigned long`, so 32/64-bit userspace compatibility deserves attention.
