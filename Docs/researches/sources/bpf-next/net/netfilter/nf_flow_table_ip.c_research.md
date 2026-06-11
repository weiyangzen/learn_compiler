# Research: sources/bpf-next/net/netfilter/nf_flow_table_ip.c

Source group: `group-004110-cdfc7a92dc47`
Grouped report: `Docs/researches/groups/group-004110-cdfc7a92dc47_research.md`

## `sources/bpf-next/net/netfilter/nf_flow_table_ip.c`
- Purpose: software datapath for flowtable forwarding for IPv4 and IPv6, including tuple extraction, encapsulation/tunnel parsing, NAT rewriting, TTL/hoplimit updates, and packet transmit.
- Important symbols: `nf_flow_state_check()`, `nf_flow_tuple_ip()/nf_flow_tuple_ipv6()`, `nf_flow_offload_ip_hook()`, `nf_flow_offload_ipv6_hook()`, `nf_flow_offload_forward()`, `nf_flow_offload_ipv6_forward()`, `nf_flow_encap_pop()/push()`, tunnel push helpers, `nf_flow_queue_xmit()`.
- Key structs/config: `nf_flowtable_ctx` tracks ingress device, parse offset, header size, and tunnel context; `nf_flow_xmit` carries resolved L2/L3 egress details; encapsulation supports VLAN, PPPoE, IPIP, and IPv6-in-IPv6.
- Dependencies: `sk_buff` parsing/mutation, checksum helpers, routing/neighbour lookup, GSO segmentation, tunnel helpers, flow lookup from core, conntrack accounting, IPv4/IPv6 header utilities.
- Integration role: this is the runtime fast path once a flow exists in the table; it rewrites packet headers based on stored tuples and emits the packet either directly, via neighbour resolution, or via XFRM.
- Risks: parse offsets and header writability checks are easy bug sources; tunnel/encap pop-push symmetry is subtle; MTU logic depends on stored tunnel counts; only limited protocols are eligible (`TCP`, `UDP`, optional `GRE`).
- Study notes: compare tuple extraction with route metadata stored by `nf_flow_table_core.c`; the hook flow is lookup -> forward validation -> decap/NAT -> decrement TTL/hoplimit -> resolve output -> enqueue.
