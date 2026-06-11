# Research: sources/bpf-next/rust/kernel/block/mq/gen_disk.rs

Source group: `group-004162-3c6c4ffe1447`
Grouped report: `Docs/researches/groups/group-004162-3c6c4ffe1447_research.md`

## `sources/bpf-next/rust/kernel/block/mq/gen_disk.rs`
Purpose: builder and owner for `struct gendisk` instances backed by blk-mq.
Important symbols: `GenDiskBuilder` fields (`rotational`, logical/physical block sizes, `capacity_sectors`), block-size validator, `build`, and owning `GenDisk<T>` that keeps the `TagSet` alive.
Dependencies/integration: allocates disks through `__blk_mq_alloc_disk`, installs a static `block_device_operations` table, writes the disk name with `NullTerminatedFormatter`, sets capacity, and publishes through `device_add_disk`.
Risks/study notes: `queue_data` crosses into C through `ForeignOwnable::into_foreign` and is recovered only on `GenDisk` drop; `ScopeGuard` is used to avoid leaks on mid-build failure. `owner` in `block_device_operations` is currently `NULL` with a TODO, so module ownership semantics are not fully modeled yet.
