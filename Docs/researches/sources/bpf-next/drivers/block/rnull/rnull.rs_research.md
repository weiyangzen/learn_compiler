# Research: sources/bpf-next/drivers/block/rnull/rnull.rs

Source group: `group-001068-3038a56cf114`
Grouped report: `Docs/researches/groups/group-001068-3038a56cf114_research.md`

## `sources/bpf-next/drivers/block/rnull/rnull.rs`
Purpose: Rust null block device implementation using blk-mq and the configfs control layer from `configfs.rs`.

Important symbols/configuration:
- `module!` declares module `rnull_mod`.
- `NullBlkModule` owns the pinned configfs subsystem.
- `NullBlkDevice::new()` builds a single-queue, depth-256 tag set and a `GenDisk`.
- `QueueData` carries `irq_mode`.
- `Operations for NullBlkDevice` implements `queue_rq`, `commit_rqs`, and `complete`.

Dependencies:
- Rust kernel block APIs: `TagSet`, `GenDiskBuilder`, mq `Operations`.
- Configfs subsystem provided by sibling module.

Integration role:
- Data-path half of the Rust null driver: configuration arrives through configfs, then `NullBlkDevice::new()` materializes a disk and request queue.
- Completion behavior changes with `IRQMode`:
  - `None`: end request inline.
  - `Soft`: defer via `complete()` callback.

Risks:
- Tag set is hard-coded to one HW queue / queue depth 256 / one map; scalability is intentionally minimal.
- `end_ok(...).expect(...)` treats failure as fatal logic error, which is consistent with comments but unforgiving if invariants change.
- Capacity uses `capacity_mib << (20 - block::SECTOR_SHIFT)`; correctness depends on `SECTOR_SHIFT` semantics staying the standard 9.

Study notes:
- `queue_rq` always succeeds logically and does no data storage, matching null block semantics.
- `commit_rqs` is intentionally empty.
