# Research: sources/bpf-next/net/batman-adv/hard-interface.c

Source group: `group-004027-087f3bbe2be4`
Grouped report: `Docs/researches/groups/group-004027-087f3bbe2be4_research.md`

## `sources/bpf-next/net/batman-adv/hard-interface.c`
- Purpose: owns hard-interface discovery, validation, activation/deactivation, primary-interface selection, notifier handling, MTU/headroom recalculation, wifi capability detection, and mesh enslaving/unenslaving.
- Important symbols/config: lifecycle/refcount (`batadv_hardif_release`, `batadv_hardif_get_by_netdev`, add/remove helpers), validation (`batadv_is_on_batman_iface`, `batadv_is_valid_iface`), wifi detection, broadcast optimization (`batadv_hardif_no_broadcast`), primary selection/update, MTU logic (`batadv_hardif_min_mtu`, `batadv_update_min_mtu`), enable/disable paths, and `batadv_hard_if_notifier`.
- Dependencies/integration: central integration point for BLA (`batadv_bla_update_orig_address`), DAT own-address initialization, gateway client stop checks, originator/send cleanup, mesh-interface linkage, algorithm-specific iface hooks, and the global packet handler registration.
- Risks: locking is split across RTNL, RCU, spinlocks, and `kref`; recursive parent lookup across namespaces avoids batman-over-batman but depends on `iflink` correctness; state transitions (`NOT_IN_USE`, `INACTIVE`, `TO_BE_ACTIVATED`, `ACTIVE`, `TO_BE_REMOVED`) are subtle; MTU warnings and fragmentation behavior are policy-heavy and can affect interoperability.
- Study notes: the key operational path is `NETDEV_REGISTER -> add hardif -> enable_interface -> notifier UP activates -> primary_if_select/update_addr`; the disable path also purges routing/originator references and outstanding packets.
