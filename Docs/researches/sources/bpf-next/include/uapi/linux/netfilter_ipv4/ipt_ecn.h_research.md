# Research: sources/bpf-next/include/uapi/linux/netfilter_ipv4/ipt_ecn.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_ipv4/ipt_ecn.h`
Purpose: compatibility wrapper mapping IPv4 ECN match names/constants to generic `xt_ecn`. Important symbols: `#define ipt_ecn_info xt_ecn_info` and enum aliases. Integration role: older iptables code can include IPv4-specific name while using generic layout; risks/study notes: real structure lives in `xt_ecn.h`.
