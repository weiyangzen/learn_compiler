# Research: sources/bpf-next/include/linux/rtnetlink.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rtnetlink.h`
Purpose: core RTNL API for sending notifications, locking global/per-net network configuration, and common dump/helper interfaces. Important symbols: `rtnetlink_send`, `rtnl_notify`, `rtnl_lock/unlock`, `ASSERT_RTNL`, RCU dereference helpers under RTNL, `struct ndo_fdb_dump_context`, `ndo_dflt_*` helpers, and `rtnl_notify_needed()`.
Dependencies/integration: central to netdevice configuration and rtnetlink message flow, interacting with net namespaces, netlink sockets, RCU, and optional small-RTNL debugging. Risks/study notes: locking model is the main contract; many helpers assume RTNL or per-net RTNL is held and encode that into debug checks.
