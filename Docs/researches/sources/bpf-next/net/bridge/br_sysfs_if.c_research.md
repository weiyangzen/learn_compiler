# Research: sources/bpf-next/net/bridge/br_sysfs_if.c

Source group: `group-004040-5d0ac8624c15`
Grouped report: `Docs/researches/groups/group-004040-5d0ac8624c15_research.md`

## `sources/bpf-next/net/bridge/br_sysfs_if.c`
- Purpose: legacy sysfs layer for per-port bridge settings and readouts.
- Important symbols/config: custom `struct brport_attribute`, `store_flag()`, per-attribute show/store handlers, `brport_sysfs_ops`, `br_sysfs_addif()`, `br_sysfs_renameif()`, and the flag-backed `BRPORT_ATTR_FLAG(...)` declarations.
- Dependencies/integration/risk notes: mutators call into the same bridge core used by netlink, notably `br_switchdev_set_port_flag()`, `br_stp_set_*()`, `br_multicast_set_port_router()`, `br_fdb_delete_by_port()`, and `nbp_backup_change()`. Writes happen under RTNL and bridge lock, then trigger `RTM_NEWLINK` notifications, so sysfs remains a compatibility control plane layered on top of netlink-visible state.
