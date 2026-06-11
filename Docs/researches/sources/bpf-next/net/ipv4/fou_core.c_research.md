# Research: sources/bpf-next/net/ipv4/fou_core.c

Source group: `group-004064-650bb1264e15`
Grouped report: `Docs/researches/groups/group-004064-650bb1264e15_research.md`

## `sources/bpf-next/net/ipv4/fou_core.c`
- Purpose: core Foo-over-UDP / Generic UDP Encapsulation implementation, covering decapsulation, GRO/GSO, generic-netlink control plane, tunnel header construction, and module/per-net lifecycle.
- Important symbols: `struct fou` stores per-socket state; `struct fou_cfg` is parsed control-plane config; receive handlers `fou_udp_recv()` and `gue_udp_recv()` decapsulate traffic; GRO paths are `fou_gro_receive()` / `gue_gro_receive()` and completion helpers; builders `__fou_build_header()` / `__gue_build_header()` support transmit encapsulation.
- Dependencies/config: uses UDP tunnel socket infrastructure, `struct ip_tunnel_encap_ops`, generic netlink (`fou_nl_family` + generated ops), per-net storage via `fou_net_id`, optional IP-tunnel registration under `CONFIG_NET_FOU_IP_TUNNELS`, and BPF helper registration via `register_fou_bpf()`.
- Integration role: sits between UDP sockets and tunnel protocols, both consuming inbound FOU/GUE packets and providing outbound encapsulation services to tunnel devices and collect-metadata flows.
- Risks/study notes: parsing is branchy and version-sensitive, especially GUE v0/v1 and remote-checksum extensions; GRO/GSO code depends on precise checksum/header offset handling; socket identity is matched by `fou_cfg_cmp()`, so netlink add/del/get semantics are tightly coupled to socket bind state; `fou_release()` removes sockets from the per-net list and releases UDP tunnel sockets asynchronously via RCU-backed state.
