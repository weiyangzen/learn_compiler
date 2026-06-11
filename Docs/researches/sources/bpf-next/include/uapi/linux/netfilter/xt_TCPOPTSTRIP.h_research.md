# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_TCPOPTSTRIP.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_TCPOPTSTRIP.h`
Purpose: target payload for stripping selected TCP options. Important symbols: bitmap helpers and `struct xt_tcpoptstrip_target_info { __u32 strip_bmap[8]; }`. Integration role: userspace builds a 256-bit option mask; risks/study notes: bit operations are ABI-visible and assume option number indexing.
