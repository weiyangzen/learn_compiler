# Research: sources/bpf-next/net/ipv4/udp_tunnel_core.c

Source group: `group-004075-cf2315678ed1`
Grouped report: `Docs/researches/groups/group-004075-cf2315678ed1_research.md`

## `sources/bpf-next/net/ipv4/udp_tunnel_core.c`
- Purpose and role: shared IPv4 UDP tunnel utilities for creating kernel UDP sockets, configuring encap/GRO hooks, notifying NIC offload code about listening ports, building tunneled UDP headers, and route lookup for tunnel transmit.
- Important symbols and dependencies: `udp_sock_create4()`, `setup_udp_tunnel_sock()`, `udp_tunnel_push_rx_port()/drop_rx_port()`, `udp_tunnel_notify_add_rx_port()/del_rx_port()`, `udp_tunnel_xmit_skb()`, `udp_tunnel_dst_lookup()`, and metadata helper `udp_tun_rx_dst()`.
- Risks and study notes: setup mutates live socket callbacks and enables GRO/offload side effects; GRO lookup registration is restricted to wildcard, kernel-owned sockets; route lookup uses optional `dst_cache`; pair this with `udp.c` encapsulation hooks and `udp_tunnel_nic.c` hardware-port tracking.
