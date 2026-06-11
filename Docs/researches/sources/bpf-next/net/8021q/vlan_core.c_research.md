# Research: sources/bpf-next/net/8021q/vlan_core.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/8021q/vlan_core.c`
- Purpose: VLAN receive fast path, VLAN-info/VID bookkeeping, and GRO/offload helpers.
- Important symbols: `vlan_do_receive()`, exported `__vlan_find_dev_deep_rcu()`, exported `vlan_dev_real_dev()`, VID management APIs `vlan_vid_add/del()`, `vlan_vids_add_by_dev()`, `vlan_filter_push_vids()`, GRO callbacks `vlan_gro_receive()` / `vlan_gro_complete()`.
- Dependencies: `vlan.h`, GRO framework, VLAN HW filter ndo hooks, RCU/call_rcu.
- Integration role: maps hardware-accelerated VLAN-tagged packets to VLAN devices, updates per-CPU stats, maintains underlay VID reference counts and hardware RX filter programming, and registers packet offloads for 802.1Q/802.1ad.
- Risks: VID bookkeeping must stay balanced because `refcount` on `vlan_vid_info` drives hardware filter lifetime. `vlan_do_receive()` may reinsert header depending on flags and port type; that path mutates skb layout carefully.
- Study notes: deep lookup climbs master-upper devices when lower slave devices themselves do not own `grp`, which matters for bonding/team topologies.
