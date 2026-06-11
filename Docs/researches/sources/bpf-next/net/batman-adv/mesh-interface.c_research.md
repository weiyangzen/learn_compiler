# Research: sources/bpf-next/net/batman-adv/mesh-interface.c

Source group: `group-004028-e0d4d96debae`
Grouped report: `Docs/researches/groups/group-004028-e0d4d96debae_research.md`

## `sources/bpf-next/net/batman-adv/mesh-interface.c`
- Purpose: implements the batman-adv mesh netdevice lifecycle and datapath edges: netdev ops, TX/RX entrypoints, VLAN object management, ethtool stats, and rtnl link registration.
- Important symbols: `batadv_interface_tx()` is the main egress classifier; it rejects nested `ETH_P_BATMAN`, runs BLA/DAT/TT hooks, decides broadcast vs unicast vs multicast-optimized forwarding, and updates per-CPU counters. `batadv_interface_rx()` decapsulates already-parsed batman-adv payload back into the local Ethernet receive path and applies AP isolation/BLA checks.
- VLAN handling centers on `batadv_meshif_vlan_get/create/destroy_vlan()`, plus netdev VLAN callbacks `batadv_interface_add_vid()` and `batadv_interface_kill_vid()`. VLAN objects are RCU-visible, `kref`-managed, and tied to TT local entries for the mesh interface MAC.
- Initialization/config: `batadv_meshif_init_early()` sets Ethernet defaults, random MAC, VLAN filter capability, noqueue/lltx flags, and ethtool ops. `batadv_meshif_init_late()` allocates per-CPU counters and initializes many atomics, with several defaults gated by `CONFIG_BATMAN_ADV_BLA`, `DAT`, `MCAST`, and `DEBUG`.
- Dependencies/integration: heavily coupled to TT (`batadv_tt_local_add/remove`, `batadv_send_skb_via_tt`), multicast (`batadv_mcast_forw_mode/send/mcsend`), DAT, gateway handling, BLA, hard-interface selection, and routing algorithm selection. `batadv_link_ops` exposes the device to rtnetlink.
- Risks: TX path mutates and may reallocate `skb` in several helpers, so header pointers are repeatedly reacquired; missing that pattern elsewhere would be dangerous. VLAN create path takes `meshif_vlan_list_lock` and then calls `batadv_meshif_vlan_get()` which itself walks under RCU; worth studying for lock/lookup conventions. Broadcast/unicast decision logic has many feature-specific drops, so regressions here can silently blackhole traffic.
- Study notes: follow the packet path from `ndo_start_xmit` into TT/DAT/gateway/multicast helpers, then compare with `batadv_interface_rx()` to understand encapsulation boundaries and where local bridge isolation is enforced.
