# Research: sources/bpf-next/include/uapi/linux/netfilter_ipv4/ipt_ECN.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_ipv4/ipt_ECN.h`
Purpose: IPv4 ECN target ABI. Important symbols: `IPT_ECN_OP_*`, `IPT_ECN_IP_MASK`, `ipt_ECN_info`. Integration role: rewrites ECN bits in IPv4/TCP headers; risks/study notes: target-side ops mirror but are distinct from match-side `xt_ecn`.
