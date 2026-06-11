# Research: sources/bpf-next/drivers/net/ipvlan/ipvlan_core.c

Source group: `group-002687-f51940124016`
Grouped report: `Docs/researches/groups/group-002687-f51940124016_research.md`

## `sources/bpf-next/drivers/net/ipvlan/ipvlan_core.c`
- Purpose: core ipvlan datapath for address lookup, RX/TX dispatch, multicast backlog handling, and protocol parsing across L2/L3/L3S modes.
- Important symbols: `ipvlan_init_secret()` seeds hash state; `ipvlan_count_rx()` updates per-CPU stats; `ipvlan_get_L3_hdr()` classifies ARP/IPv4/IPv6/ICMPv6 NS; `ipvlan_addr_lookup()` resolves destination/source IPs against per-port hash tables; `ipvlan_queue_xmit()` and `ipvlan_handle_frame()` are the main TX/RX entry points.
- Dependencies/config: relies on `ipvlan.h` types (`ipvl_port`, `ipvl_dev`, `ipvl_addr`), RCU/list/hlist APIs, per-CPU stats, routing helpers (`ip_route_output_flow`, `ip6_route_output`), and `CONFIG_IPV6` / `CONFIG_IPVLAN_L3S` feature gates.
- Integration role: this is the shared engine used by `ipvlan_main.c` for registered netdevices and by `ipvlan_l3s.c` for L3S address classification; multicast packets are deferred through `port->backlog` and processed by workqueue `ipvlan_process_multicast()`.
- Risks: concurrency is subtle around `addrs_lock`, RCU traversal, skb cloning/sharing, and deferred multicast ownership; malformed L3 parsing or wrong `skb->dev` reassignment would misroute traffic across namespaces.
- Study notes: follow the two hot paths separately: outbound `ipvlan_queue_xmit()` and inbound `ipvlan_handle_frame()`; mode-specific behavior is concentrated in `ipvlan_xmit_mode_l2/l3()` and `ipvlan_handle_mode_l2/l3()`.
