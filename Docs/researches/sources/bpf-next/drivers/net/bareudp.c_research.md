# Research: sources/bpf-next/drivers/net/bareudp.c

Source group: `group-002352-e3f0a5864e5e`
Grouped report: `Docs/researches/groups/group-002352-e3f0a5864e5e_research.md`

## `sources/bpf-next/drivers/net/bareudp.c`
- Purpose: generic virtual netdevice for “bare” UDP encapsulation of non-Ethernet payloads such as IPv4/IPv6 and MPLS, configured through rtnetlink.
- Important symbols/config: `struct bareudp_dev` stores per-device ethertype/port/socket/GRO state; RX path `bareudp_udp_encap_recv()` decapsulates UDP, infers inner protocol based on configured ethertype plus `multi_proto_mode`, attaches metadata dst, handles ECN decapsulation, and feeds GRO; TX path is split between `bareudp_xmit_skb()` and `bareudp6_xmit_skb()` for IPv4/IPv6 outer tunnels using `skb_tunnel_info`; netlink config comes from `bareudp_policy`, `bareudp2info()`, `bareudp_configure()`, and `bareudp_link_ops`.
- Dependencies/integration: built on UDP tunnel helpers (`setup_udp_tunnel_sock`, `udp_tunnel_*_dst_lookup`, `udp_tunnel*_xmit_skb`), metadata dst, GRO cells, per-net namespace registration, and rtnl link creation; `ndo_fill_metadata_dst` precomputes source addressing and ports for offloaded users.
- Risks/study notes: uniqueness is enforced only by UDP destination port within a netns, not by full `(port, ethertype)` tuple; RX protocol inference is intentionally strict and drops mismatches; socket lifetime uses RCU plus `synchronize_net()`, so study shutdown/open races around `bareudp->sock` carefully.
