# Research: sources/bpf-next/net/openvswitch/actions.c

Source group: `group-004120-60c7cdacd92e`
Grouped report: `Docs/researches/groups/group-004120-60c7cdacd92e_research.md`

## `sources/bpf-next/net/openvswitch/actions.c`
Purpose: action execution engine for OVS flows, covering output, header mutation, recirculation, sampling, clone, NSH/MPLS/VLAN/Ethernet push/pop, meter, conntrack handoff, fragmentation, and deferred execution. Important symbols: `ovs_execute_actions()`, `do_execute_actions()`, `clone_execute()`, deferred-action FIFO helpers, protocol mutators like `push_nsh()/pop_nsh()`, `set_ipv4()/set_ipv6()/set_tcp()/set_udp()/set_sctp()`, and output/upcall helpers such as `do_output()` and `output_userspace()`. Dependencies/integration: sits on top of `datapath.h`, `flow.h`, `vport.h`, `conntrack.h`, meter support, and exported NSH helpers; it mutates `sw_flow_key` in parallel with skb edits and feeds recirculated packets back into `ovs_dp_process_packet()`. Risks/study notes: validity of cached flow keys is explicit (`SW_FLOW_KEY_INVALID`); recursive action depth is bounded and overflow falls back to deferred FIFOs or drops; checksum and conntrack clearing rules are scattered across mutators, so packet metadata coherence is the main thing to audit.
