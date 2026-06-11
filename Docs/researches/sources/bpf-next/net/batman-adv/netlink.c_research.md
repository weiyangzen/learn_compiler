# Research: sources/bpf-next/net/batman-adv/netlink.c

Source group: `group-004028-e0d4d96debae`
Grouped report: `Docs/researches/groups/group-004028-e0d4d96debae_research.md`

## `sources/bpf-next/net/batman-adv/netlink.c`
- Purpose: generic-netlink control plane for batman-adv: mesh settings, hard-interface settings, VLAN settings, throughput meter control, data dumps, and multicast notifications.
- Important symbols: `batadv_netlink_family` registers the family, policy, operation table, multicast groups, and `pre_doit/post_doit` hooks. `batadv_pre_doit()` resolves and stores mesh/hardif/VLAN objects in `info->user_ptr[]` based on internal op flags; `batadv_post_doit()` releases them.
- Configuration surface: `batadv_netlink_mesh_fill()` and `batadv_netlink_set_mesh()` expose and mutate mesh-wide state such as OGM aggregation, AP isolation, isolation marks, bonding, BLA/DAT enablement, fragmentation, gateway parameters, hop penalty, debug log level, multicast force-flood/fanout, and `orig_interval`. Several attributes are `#ifdef`-guarded by optional features.
- Object-specific handlers: hard-interface get/set/dump use `batadv_netlink_hardif_fill()` and support per-hardif hop penalty plus BATMAN_V ELP/throughput override. VLAN get/set/notify expose `BATADV_ATTR_VLANID` and AP isolation.
- Dependencies/integration: validates mesh devices via `batadv_meshif_is_valid()`, resolves hard interfaces through hardif helpers, resolves VLANs through mesh VLAN helpers, and delegates many dump paths to other subsystems (`algo`, `tt`, `orig`, `gw`, `bla`, `dat`, `mcast`).
- Netlink ABI details: `batadv_netlink_policy` is the attribute schema visible to userspace; multicast groups `CONFIG` and `TPMETER` drive async notifications. `resv_start_op = BATADV_CMD_SET_VLAN + 1` marks commands after setters as reserved for stricter validation policy.
- Risks: setters mostly perform minimal semantic validation beyond type/range clamps; behavior often relies on downstream helpers. `batadv_pre_doit()` multiplexes `info->user_ptr[1]` between hardif and VLAN, enforced by internal flag checks; extending ops incorrectly could break lifetime handling.
- Study notes: this file is the best entrypoint for discovering externally configurable state and the netlink ABI names corresponding to internal atomics/flags.
