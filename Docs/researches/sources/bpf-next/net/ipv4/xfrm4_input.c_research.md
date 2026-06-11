# Research: sources/bpf-next/net/ipv4/xfrm4_input.c

Source group: `group-004075-cf2315678ed1`
Grouped report: `Docs/researches/groups/group-004075-cf2315678ed1_research.md`

## `sources/bpf-next/net/ipv4/xfrm4_input.c`
- Purpose and role: IPv4 XFRM/IPsec receive-side glue, especially UDP encapsulation handling for ESP-in-UDP and GRO handoff into ESP processing.
- Important symbols and dependencies: `xfrm4_transport_finish()`, `xfrm4_udp_encap_rcv()`, `xfrm4_gro_udp_encap_rcv()`, `xfrm4_rcv()`, helper `__xfrm4_udp_encap_rcv()`, and dependencies on XFRM offload, GRO, routing, and UDP socket `encap_type`.
- Risks and study notes: encapsulation logic distinguishes keepalives, IKE, and ESP payloads by peeking into UDP payload bytes; packet header surgery (`tot_len`, pulls, transport header reset) must stay consistent before handing to XFRM core; study this with `udp.c` `UDP_ENCAP` sockopt handling.
