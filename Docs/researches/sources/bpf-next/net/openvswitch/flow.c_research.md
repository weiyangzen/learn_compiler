# Research: sources/bpf-next/net/openvswitch/flow.c

Source group: `group-004121-ab47a604427d`
Grouped report: `Docs/researches/groups/group-004121-ab47a604427d_research.md`

## `sources/bpf-next/net/openvswitch/flow.c`
- Purpose: extracts flow keys from packets and maintains per-flow runtime stats.
- Important symbols: `ovs_flow_used_time()`, `ovs_flow_stats_update/get/clear()`, `key_extract()`, `key_extract_l3l4()`, `ovs_flow_key_extract()`, `ovs_flow_key_extract_userspace()`, IPv6 helpers like `get_ipv6_ext_hdrs()` and `parse_ipv6hdr()`.
- Dependencies: tightly coupled to `flow.h`, `flow_netlink.h`, `conntrack.h`, `datapath.h`, `vport.h`, and many core networking headers for IP/IPv6/MPLS/NSH/ND parsing.
- Integration role: this is the ingress normalization layer for OVS datapath matching. It converts `skb` state plus tunnel metadata into `struct sw_flow_key`, then later logic can hash/match that key.
- Risks: packet parsing mutates skb header pointers and sometimes data position; callers must expect that. Error handling distinguishes malformed packets from pull/linearization failures. Conntrack metadata overlaps with some protocol-specific key space, so userspace metadata validation matters.
- Risks: stats path mixes preallocated CPU0 stats with lazily allocated per-CPU stats under RCU and spinlocks; subtle races are handled, but this is concurrency-sensitive code.
- Study notes: VLAN parsing supports accelerated tags and stacked VLANs; ICMPv6 ND parsing zeroes fields on duplicate link-layer options instead of hard-failing; IPv6 fragment handling intentionally stops transport parsing for later fragments.
