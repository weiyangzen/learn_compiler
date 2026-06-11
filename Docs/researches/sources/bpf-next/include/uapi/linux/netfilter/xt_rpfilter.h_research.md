# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_rpfilter.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_rpfilter.h`
Purpose: reverse-path-filter match payload. Important symbols: loose/valid-mark/accept-local/invert bits, `xt_rpfilter_info`. Integration role: applies routing lookup-based anti-spoof checks inside xtables; risks/study notes: option mask is only exposed under `__KERNEL__`, so userspace should stick to documented bits.
