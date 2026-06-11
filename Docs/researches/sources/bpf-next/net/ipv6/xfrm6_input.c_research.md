# Research: sources/bpf-next/net/ipv6/xfrm6_input.c

Source group: `group-004084-d75c0d6e1f7d`
Grouped report: `Docs/researches/groups/group-004084-d75c0d6e1f7d_research.md`

## `sources/bpf-next/net/ipv6/xfrm6_input.c`
IPv6 XFRM/IPsec receive-side helper code. It bridges IPv6 packets, ESP-in-UDP decapsulation, GRO handling, and generic xfrm input/state lookup.

Important symbols and configuration:
- `xfrm6_rcv_spi` seeds skb control blocks and calls `xfrm_input`.
- `xfrm6_transport_finish` restores protocol/header state after transport-mode processing and reinjects through IPv6 receive or GRO reinjection paths.
- `xfrm6_udp_encap_rcv` and `xfrm6_gro_udp_encap_rcv` detect ESP-in-UDP versus keepalive/IKE traffic and hand ESP to XFRM.
- `xfrm6_input_addr` performs inbound SA lookup with progressively wider wildcard matching.

Dependencies and integration role:
- Uses generic XFRM infrastructure (`xfrm_input`, `xfrm_state_lookup_byaddr`, `secpath_set`), IPv6 GRO, and UDP encapsulation hooks.
- Complements `udp.c` tunnel receive/error paths and `xfrm6_protocol.c` protocol demux.

Risks and study notes:
- Encapsulation parsing is deliberately conservative; keepalive/IKE versus ESP classification is a key correctness boundary.
- `xfrm6_transport_finish` has separate GRO and non-GRO reinjection logic; L2 header preservation matters when VLANs exist.
- SA lookup in `xfrm6_input_addr` accepts wildcard states under specific flags; policy/state mismatches are easy to misunderstand.
