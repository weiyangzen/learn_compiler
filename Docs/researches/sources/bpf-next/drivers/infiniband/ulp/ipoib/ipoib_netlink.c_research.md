# Research: sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_netlink.c

Source group: `group-002011-bfe2c88514bb`
Grouped report: `Docs/researches/groups/group-002011-bfe2c88514bb_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_netlink.c`
- Purpose: registers `rtnl_link_ops` for `ipoib` links, enabling netlink creation of child IPoIB interfaces and netlink-based inspection/modification of P_Key, mode, and UMCAST settings.
- Important symbols/configuration: `ipoib_policy[]` validates `IFLA_IPOIB_{PKEY,MODE,UMCAST}` as `NLA_U16`; `ipoib_link_ops` supplies `newlink`, `dellink`, `changelink`, `fill_info`, and queue-count sizing.
- Integration role: `ipoib_netlink_init()`/`fini()` are called at module init/exit. `ipoib_new_child_link()` bootstraps a child by calling `ipoib_intf_init()` then `__ipoib_vlan_add()`, reusing VLAN-child logic for RTNL-created devices.
- Dependencies: rtnetlink, netlink attribute APIs, netdevice indexing, and local IPoIB helpers like `ipoib_set_mode()` and `ipoib_set_umcast()`.
- Risks/study notes: `ipoib_changelink()` calls `ipoib_set_mode()` using the same string interface as sysfs, so mode-change side effects are shared. Child creation refuses nesting under an existing child interface.
