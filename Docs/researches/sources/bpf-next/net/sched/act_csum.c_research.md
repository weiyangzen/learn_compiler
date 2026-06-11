# Research: sources/bpf-next/net/sched/act_csum.c

Source group: `group-004128-b95cbd82e8f6`
Grouped report: `Docs/researches/groups/group-004128-b95cbd82e8f6_research.md`

## `sources/bpf-next/net/sched/act_csum.c`
- Purpose: recomputes checksums after packet mangling, across IPv4/IPv6 and several upper-layer protocols.
- Important symbols: protocol helpers such as `tcf_csum_ipv4_tcp()`, `tcf_csum_ipv6_udp()`, `tcf_csum_sctp()`; top-level `tcf_csum_act()` handles VLAN-unwrapping and dispatch; `tcf_csum_offload_act_setup()` maps to `FLOW_ACTION_CSUM`.
- Dependencies/configuration: protocol helpers from IP/TCP/UDP/ICMP/SCTP stacks, skb writability helpers, tc action framework, offload flow-action support.
- Integration role: commonly paired with packet-editing actions so software or hardware pipelines can restore checksum correctness.
- Risks: packet pulls/writability failures drop the packet; some odd packets are intentionally ignored rather than rejected (`ignore_obscure_skb`); GSO packets often bypass recalculation; nested VLAN handling temporarily mutates skb data pointers and then restores them.
- Study notes: the `update_flags` bitmask is the feature selector; understanding that mask is key to understanding why a checksum was or was not touched.
