# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_string.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_string.h`
Purpose: text-search match ABI. Important symbols: algorithm/pattern size limits, invert/ignorecase flags, `xt_string_info` with offsets and `ts_config *`. Integration role: passes Boyer-Moore/KMP-like search parameters into kernel textsearch; risks/study notes: pattern length and algorithm name are fixed-size ABI fields.
