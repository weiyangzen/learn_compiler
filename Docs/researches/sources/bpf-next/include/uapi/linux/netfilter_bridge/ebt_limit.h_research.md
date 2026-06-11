# Research: sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_limit.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_limit.h`
Purpose: bridge-table rate-limit match ABI. Important symbols: `EBT_LIMIT_SCALE`, `ebt_limit_info` token-bucket fields. Integration role: bridge analogue of `xt_limit`; risks/study notes: exposes runtime bookkeeping fields, so userspace should only set documented rate/burst values.
