# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_TEE.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_TEE.h`
Purpose: target payload for packet cloning/teeing. Important symbols: `struct xt_tee_tginfo` with gateway address, output interface name, opaque private pointer; depends on `union nf_inet_addr`. Integration role: duplicates traffic to another nexthop/interface; risks/study notes: fixed interface buffer size and private pointer padding are part of the binary layout.
