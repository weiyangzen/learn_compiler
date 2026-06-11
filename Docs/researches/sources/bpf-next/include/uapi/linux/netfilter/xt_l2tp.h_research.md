# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_l2tp.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_l2tp.h`
Purpose: L2TP match ABI. Important symbols: `xt_l2tp_type`, field-selection bits, `xt_l2tp_info`. Integration role: supports matching tunnel/session/version/type values; risks/study notes: payload validity depends on `flags` telling kernel which fields to inspect.
