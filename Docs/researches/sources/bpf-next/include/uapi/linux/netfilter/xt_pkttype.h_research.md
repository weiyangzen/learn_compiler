# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_pkttype.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_pkttype.h`
Purpose: packet-type match payload. Important symbol: `xt_pkttype_info { pkttype, invert; }`. Integration role: matches L2 packet type classifications such as broadcast/multicast/host; risks/study notes: integer values come from skb packet type definitions outside this file.
