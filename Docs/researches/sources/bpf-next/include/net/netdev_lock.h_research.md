# Research: sources/bpf-next/include/net/netdev_lock.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netdev_lock.h`
Purpose: helpers defining when/how per-netdevice instance locks vs RTNL should be used. Important symbols are try/assert helpers, `netdev_need_ops_lock()`, lock/unlock wrappers for ops/full/compat modes, lockdep comparison/class setup, and `netdev_lock_dereference()`. Dependencies include lockdep, netdevice, rtnetlink, and optionally net shaper; integration role is lock policy normalization for modern netdev ops and queue-management paths. Risks/study notes: semantics depend on `request_ops_lock`, `queue_mgmt_ops`, and possibly `net_shaper_ops`; lock ordering between multiple devices is only allowed under RTNL per `netdev_lock_cmp_fn()`.
