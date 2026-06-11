# Research: sources/bpf-next/include/uapi/linux/tc_act/tc_ct.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_act/tc_ct.h`
Purpose: tc conntrack action ABI. Important symbols: `TCA_CT_*` attrs for zone, mark, labels, NAT IPv4/IPv6 ranges, ports, helper metadata, action bits `TCA_CT_ACT_*`, and empty `struct tc_ct { tc_gen; }`; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: netlink schema for tc-based conntrack commit/clear/NAT/helper operations. Risks/study: attribute types are heterogeneous and partly endian-qualified in comments; enum growth must be append-only.
