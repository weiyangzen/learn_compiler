# Research: sources/bpf-next/drivers/net/loopback.c

Source group: `group-002687-f51940124016`
Grouped report: `Docs/researches/groups/group-002687-f51940124016_research.md`

## `sources/bpf-next/drivers/net/loopback.c`
- Purpose: implements the per-netns loopback device and the global `blackhole_netdev` used to sink expired/invalid dst traffic.
- Important symbols: `loopback_xmit()` reinjects skbs through `__netif_rx()` and updates lightweight per-CPU stats; `dev_lstats_read()` aggregates loopback stats; `loopback_net_init()` allocates/registers `lo`; `blackhole_netdev_xmit()` and `blackhole_neigh_construct()` discard traffic.
- Dependencies/config: standard netdevice APIs, per-net initialization via `pernet_operations`, per-CPU lightweight stats (`pcpu_lstats`), and scheduler activation for the blackhole device.
- Integration role: foundational networking infrastructure rather than a layered virtual NIC; `loopback_net_ops` is consumed by core net namespace setup, and `blackhole_netdev` is exported for dst handling elsewhere.
- Risks: very little policy logic, but correctness depends on preserving skb timestamp/dst semantics before reinjection; `init_net` loopback registration failure panics the kernel.
- Study notes: `gen_lo_setup()` is the shared constructor worth memorizing; it explains why loopback and blackhole look similar despite different transmit behavior.
