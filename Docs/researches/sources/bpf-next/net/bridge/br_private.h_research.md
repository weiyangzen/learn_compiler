# Research: sources/bpf-next/net/bridge/br_private.h

Source group: `group-004040-5d0ac8624c15`
Grouped report: `Docs/researches/groups/group-004040-5d0ac8624c15_research.md`

## `sources/bpf-next/net/bridge/br_private.h`
- Purpose: central private bridge header defining core data structures, flags, inline helpers, and subsystem interfaces for FDB, VLAN, multicast, STP, switchdev, netfilter, MRP, CFM, sysfs, and forwarding.
- Important symbols/config: `struct net_bridge`, `struct net_bridge_port`, `struct net_bridge_vlan`, `struct net_bridge_vlan_group`, `struct net_bridge_fdb_entry`, `struct br_input_skb_cb`, `enum net_bridge_opts`, plus helpers such as `br_vlan_should_use()`, `br_vlan_valid_range()`, `br_afspec_cmd_to_rtm()`, `br_opt_get()`, and the many `CONFIG_*` stubbed APIs.
- Dependencies/integration/risk notes: every file in this subset hangs off this header. Study the inline helpers before changing behavior: many invariants are encoded here rather than in call sites, especially around placeholder VLAN entries, lockless state access, multicast/VLAN feature stubs, and switchdev/netfilter compile-time fallbacks.
