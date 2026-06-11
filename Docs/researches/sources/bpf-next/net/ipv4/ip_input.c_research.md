# Research: sources/bpf-next/net/ipv4/ip_input.c

Source group: `group-004065-7d98b028d420`
Grouped report: `Docs/researches/groups/group-004065-7d98b028d420_research.md`

## `sources/bpf-next/net/ipv4/ip_input.c`
- Purpose: IPv4 ingress path from L2 receive into routing, defragmentation, protocol delivery, and batched list receive.
- Important symbols: `ip_rcv_core()` validates the IPv4 header, checksum, total length, trims padding, resets `IPCB`, and detaches socket ownership; `ip_rcv_finish_core()` handles early demux, routing, option processing, and multicast/broadcast sanity; `ip_local_deliver()` defragments local-delivery fragments then runs `NF_INET_LOCAL_IN`.
- Protocol delivery: `ip_protocol_deliver_rcu()` runs raw sockets first, checks xfrm policy for non-`no_policy` protocols, invokes protocol handlers via indirect call, and supports handler-requested resubmission with a new protocol number.
- Fast-path features: `tcp_v4_early_demux()` and `udp_v4_early_demux()` can attach `skb->sk` and cached `rx_dst`; `ip_extract_route_hint()` / `ip_list_rcv_finish()` batch packets sharing dst to reduce repeated work.
- Dependencies and integration: tied to raw sockets, xfrm, netfilter prerouting/local-in, routing, `ip_options`, defrag, L3 master devices, and transport protocol dispatch tables.
- Risks: skb sharing/orphaning rules are subtle; early-demux depends on transport header pullability and only runs for non-fragment packets; L2 multicast frames with unicast IPv4 dst can be dropped under device policy.
- Study notes: this is the main IPv4 receive pipeline, with `ip_rcv()` for single skb and `ip_list_rcv()` for list processing; routing, option handling, and protocol dispatch are intentionally factored into separate helpers.
