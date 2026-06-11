# Research: sources/bpf-next/drivers/net/team/team_core.c

Source group: `group-002705-efee8c7a819d`
Grouped report: `Docs/researches/groups/group-002705-efee8c7a819d_research.md`

## `sources/bpf-next/drivers/net/team/team_core.c`
Purpose: main Ethernet team virtual netdevice implementation, covering mode registration/switching, port enslaving, RX/TX data paths, options, stats, generic netlink control plane, and notifier integration.

- Important symbols: option framework (`team_option`, `team_option_inst`, `team_options_register/unregister`, `team_option_set/get`), mode framework (`team_mode_register`, `team_change_mode`), port control (`team_port_add/del`, RX/TX enable paths), queue override machinery, netdev ops `team_netdev_ops`, rtnl link ops `team_link_ops`, and generic-netlink family `team_nl_family`.
- Dependencies: `linux/if_team.h` for core structs and mode API, generic netlink, rtnetlink, notifier chain, VLAN syncing, netpoll, ethtool, and generated `team_nl.h` policy/ops tables.
- Integration role: registers link kind `"team"`, exposes mode-independent options like `mode`, `notify_peers_*`, `mcast_rejoin_*`, and per-port controls, then delegates data-plane behavior to currently selected `team_mode`.
- Concurrency model: RTNL guards most structural mutations; RX/TX fast paths use RCU and per-CPU stats; delayed works emit peer notifications and multicast rejoins outside direct control-plane calls.
- Risks: this file mixes many concerns and lifetimes; mode changes require no ports present; port addition/removal unwinds many stacked side effects; option/event broadcasting toggles `changed/removed` bits in-place, so ordering matters; notifier recursion is explicitly guarded via `team->notifier_ctx`.
- Study notes: the file is easiest to read in layers: option system, mode system, port lifecycle, netdev ops, netlink/event emission, notifier handling. Queue override (`queue_id`/`priority`) is a secondary TX selection path independent of mode logic.
