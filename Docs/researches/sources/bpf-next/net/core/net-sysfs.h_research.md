# Research: sources/bpf-next/net/core/net-sysfs.h

Source group: `group-004049-efe89965231c`
Grouped report: `Docs/researches/groups/group-004049-efe89965231c_research.md`

## `sources/bpf-next/net/core/net-sysfs.h`
- Purpose: small public header for net core sysfs/kobject entry points.
- Important symbols/config:
  - Declares lifecycle helpers: `netdev_kobject_init()`, `netdev_register_kobject()`, `netdev_unregister_kobject()`.
  - Declares queue update/ownership helpers: `net_rx_queue_update_kobjects()`, `netdev_queue_update_kobjects()`, `netdev_change_owner()`.
  - Exposes `rps_default_mask_mutex` and `DECLARE_STATIC_KEY_FALSE(skb_defer_disable_key)`.
- Dependencies: relies on `struct net_device`/`struct net`; intended for other net core code, not user-space.
- Integration role: thin interface layer used by other core networking code to create/remove sysfs objects without including the full implementation.
- Risks:
  - Minimal header, but exported globals (`rps_default_mask_mutex`, static key declaration) are synchronization-sensitive cross-file contracts.
- Study notes:
  - The header confirms `net-sysfs.c` is not private-only; queue sysfs management is a shared subsystem.
