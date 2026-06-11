# Research: sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_vlan.c

Source group: `group-002011-bfe2c88514bb`
Grouped report: `Docs/researches/groups/group-002011-bfe2c88514bb_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_vlan.c`
- Purpose: implements child IPoIB interface creation/deletion keyed by P_Key, including legacy sysfs-based VLAN-style children and shared registration helpers used by netlink.
- Important symbols/configuration: `__ipoib_vlan_add()` is the common registration path; `IPOIB_LEGACY_CHILD` vs `IPOIB_RTNL_CHILD` changes uniqueness rules and sysfs exposure; sysfs `parent` is only created for legacy children.
- Integration role: called from sysfs handlers in `ipoib_main.c` and from `ipoib_netlink.c` for RTNL-created children. Deletion is deferred to global workqueue because sysfs callbacks cannot safely call `unregister_netdev()` while interacting with RTNL/sysfs teardown.
- Dependencies: netdevice registration APIs, capability checks, RTNL locking, workqueues, and the parent’s `child_intfs` list.
- Risks: legacy children must have unique P_Keys because sysfs deletion identifies by P_Key only; RTNL children do not share that restriction. Error handling is careful because `register_netdevice()` may or may not invoke `priv_destructor`, so callers must respect the comments around ownership.
