# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_u32.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_u32.h`
Purpose: generic u32-expression match ABI. Important symbols: op enum, location/value elements, `XT_U32_MAXSIZE`, `xt_u32_test`, `xt_u32`. Integration role: compact instruction-like format for extracting header fields and comparing ranges; risks/study notes: fixed-size arrays cap expression complexity and are ABI-visible.
