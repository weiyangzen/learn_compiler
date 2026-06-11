# Research: sources/bpf-next/drivers/md/dm-bio-prison-v2.c

Source group: `group-002075-79ae73c0b5fe`
Grouped report: `Docs/researches/groups/group-002075-79ae73c0b5fe_research.md`

## `sources/bpf-next/drivers/md/dm-bio-prison-v2.c`
- Purpose: Second-generation bio prison with explicit shared/exclusive lock levels, quiescing support, and a single global RB-tree protected by one spinlock.
- Important symbols/configuration: `dm_cell_get_v2()` grants or defers shared access based on exclusive-lock level; `dm_cell_lock_v2()` acquires exclusive locks and may require quiescing; `dm_cell_quiesce_v2()` queues a continuation after shared holders drain; `dm_cell_lock_promote_v2()` raises exclusive level; `dm_cell_unlock_v2()` releases held bios and possibly erases the cell.
- Dependencies/integration: Uses workqueues for deferred continuation execution, mempool-backed cell allocation, and RB-tree lookup by overlapping range key. Exports GPL symbols for DM clients that need more nuanced lock semantics than v1.
- Risks: Starvation is explicitly acknowledged in comments for lock promotion and shared-lock granting. Because all cells share one prison-wide spinlock, scalability differs materially from v1’s sharded design.
- Study notes: Conceptually, v2 shifts from “one holder plus queued inmates” to “range lock manager with shared/exclusive levels and delayed continuation.”
