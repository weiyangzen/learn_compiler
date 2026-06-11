# Research: sources/bpf-next/samples/bpf/xdp_tx_iptunnel_kern.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/xdp_tx_iptunnel_kern.c`
- Purpose: XDP encapsulation sample that wraps matching IPv4 or IPv6 packets in an outer IPv4/IPv6 tunnel header and transmits them back out with `XDP_TX`.
- Key pieces: `vip2tnl` hash maps service VIP tuples to tunnel metadata; `rxcnt` per-CPU array counts encapsulated packets by protocol; `handle_ipv4()` and `handle_ipv6()` parse the inner L3/L4 headers, look up `struct vip`, expand headroom with `bpf_xdp_adjust_head()`, build outer Ethernet/IP headers, and transmit.
- Integration/risk/study notes: configured by `xdp_tx_iptunnel_user.c`; only exact VIP matches are encapsulated and only v4-in-v4 or v6-in-v6 are supported; checksum handling is manual for IPv4 and absent for inner L4 because the packet is only encapsulated, not modified.
