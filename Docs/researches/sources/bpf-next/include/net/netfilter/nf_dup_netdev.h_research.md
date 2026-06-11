# Research: sources/bpf-next/include/net/netfilter/nf_dup_netdev.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/nf_dup_netdev.h`
Purpose: nftables/netdev duplicate-forward helper declarations and recursion control. Important symbols are `nf_dup_netdev_egress()`, `nf_fwd_netdev_egress()`, `NF_RECURSION_LIMIT`, `nf_get_nf_dup_skb_recursion()`, and offload helper declaration. Dependencies include nftables packet info, netdevice, scheduler/current, and per-CPU softnet data; integration role is egress duplication/forwarding actions for netdev family rules plus offload plumbing. Risks/study notes: recursion tracking differs between RT and non-RT builds, which matters for reentrancy protection.
