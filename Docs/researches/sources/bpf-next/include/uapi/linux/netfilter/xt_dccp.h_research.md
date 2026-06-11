# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_dccp.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_dccp.h`
Purpose: DCCP match payload. Important symbols: source/dest port ranges, type mask, option, flag and invert masks. Integration role: enables protocol-specific filtering on DCCP headers; risks/study notes: `flags` chooses which tests are active, so unset fields are ignored.
