# Research: sources/bpf-next/include/net/udp_tunnel.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/net/udp_tunnel.h`

- Purpose: shared API for UDP-based tunnel sockets, transmit helpers, GRO/offload integration, and NIC UDP port offload bookkeeping.
- Important symbols/configuration: `struct udp_port_cfg`, `udp_sock_create{4,6}()`, `struct udp_tunnel_sock_cfg`, parsable tunnel types enum, `udp_tunnel_info`, transmit functions `udp_tunnel_xmit_skb()` / `udp_tunnel6_xmit_skb()`, partial-offload helpers, and large `udp_tunnel_nic_info` / `udp_tunnel_nic_ops` infrastructure.
- Dependencies: `udp.h`, `ip_tunnels.h`, optional IPv6, netdevice notifiers, rtnl, NIC feature flags like `NETIF_F_RX_UDP_TUNNEL_PORT`.
- Integration role: it is the contract between tunnel drivers, UDP core, and NIC drivers that want checksum/GRO/port-table offloads or port notifications.
- Risks/study notes: comments explicitly call UDP tunnel port notifications “best-effort”; many helpers are no-ops if `CONFIG_INET` / `CONFIG_NET_UDP_TUNNEL` are off; lock expectations vary (`ASSERT_RTNL`, custom NIC ops lock); partial GSO handling mutates `gso_type`, so ordering with other encapsulations matters.
