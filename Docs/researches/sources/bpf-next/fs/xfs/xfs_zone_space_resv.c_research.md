# Research: sources/bpf-next/fs/xfs/xfs_zone_space_resv.c

Source group: `group-003709-5b9a51bf9b2c`
Grouped report: `Docs/researches/groups/group-003709-5b9a51bf9b2c_research.md`

## `sources/bpf-next/fs/xfs/xfs_zone_space_resv.c`
- Purpose: reserved-space accounting and waiter management for zoned realtime allocations.
- Important symbols: `xfs_zoned_default_resblks`, `xfs_zoned_space_reserve`, `xfs_zoned_space_unreserve`, `xfs_zoned_add_available`, waiter queue struct `xfs_zone_reservation`, internal helpers `xfs_zoned_reserve_available` and greedy fallback `xfs_zoned_reserve_extents_greedy`.
- Dependencies/config: depends on freecounter APIs, inodegc flushing, GC-thread wakeups, and `zi_reclaim_reservations` ordering.
- Integration role: separates “total free RT extents” from “instantly writable RT extents”, ensuring user writers, GC, and reserved pools do not deadlock each other.
- Risks: two counters (`XC_FREE_RTEXTENTS` vs `XC_FREE_RTAVAILABLE`) must stay consistent; waiter ordering is FIFO-like via list traversal; `XFS_ZR_RESERVED` bypasses wait-list fairness by design.
- Study notes: this file explains the allocator’s two-space model better than comments elsewhere.
