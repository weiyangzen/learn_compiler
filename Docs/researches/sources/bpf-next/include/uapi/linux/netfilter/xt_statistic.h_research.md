# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_statistic.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_statistic.h`
Purpose: probabilistic/nth-packet match ABI. Important symbols: mode enum, invert flag, `xt_statistic_info` union for random or nth mode, opaque master pointer. Integration role: implements sampling and nth-packet selection; risks/study notes: union interpretation depends on `mode`.
