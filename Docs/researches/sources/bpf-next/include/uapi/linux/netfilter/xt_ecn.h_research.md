# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_ecn.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_ecn.h`
Purpose: ECN match ABI. Important symbols: `XT_ECN_*` op bits, `XT_ECN_IP_MASK`, `xt_ecn_info` union for IP/TCP tests. Integration role: matches ECN bits in IP or TCP headers; risks/study notes: operation bitmask determines which subfields are meaningful.
