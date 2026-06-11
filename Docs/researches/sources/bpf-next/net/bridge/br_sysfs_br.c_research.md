# Research: sources/bpf-next/net/bridge/br_sysfs_br.c

Source group: `group-004040-5d0ac8624c15`
Grouped report: `Docs/researches/groups/group-004040-5d0ac8624c15_research.md`

## `sources/bpf-next/net/bridge/br_sysfs_br.c`
- Purpose: legacy sysfs exposure for bridge-wide knobs, status, timers, and binary FDB export.
- Important symbols/config: `store_bridge_parm()`, many `DEVICE_ATTR_*` bridge attributes, `brforward_read()`, `bridge_group`, `bridge_forward`, `br_sysfs_addbr()`, `br_sysfs_delbr()`. The file explicitly states new options should be added via netlink, not sysfs.
- Dependencies/integration/risk notes: reuses the same core setters as netlink (`br_set_*`, `br_stp_set_enabled()`, `br_vlan_*`, `br_multicast_*`, `br_boolopt_toggle()`), and runs under RTNL with capability checks. Extack strings are logged to kernel messages rather than returned as structured netlink feedback, so observability differs from the rtnetlink path.
