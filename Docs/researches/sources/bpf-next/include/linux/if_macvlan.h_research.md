# Research: sources/bpf-next/include/linux/if_macvlan.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/if_macvlan.h`
- Purpose: internal macvlan/macvtap device definitions and helpers.
- Important symbols: `struct macvlan_dev`, multicast filter bitmap sizing, `macvlan_count_rx()`, registration helpers, `macvlan_dev_real_dev()`, `macvlan_accel_priv()`, `macvlan_supports_dest_filter()`, `macvlan_release_l2fw_offload()`.
- Dependencies/integration: depends on VLAN percpu stats, rtnetlink, netlink, per-CPU stats sync, and `netdevice_tracker`. Integrates with lower device unicast lists and optional netpoll.
- Risks: `macvlan_count_rx()` uses per-CPU stats update discipline; callers must be in suitable context. `macvlan_release_l2fw_offload()` mutates lowerdev UC filters and clears accelerator state, so ordering matters.
- Study notes: `mode` is the key policy field; many behaviors hinge on whether the device is private/VEPA/bridge.
