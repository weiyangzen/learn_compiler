# Research: sources/bpf-next/fs/btrfs/space-info.c

Source group: `group-003544-3d0d1f0c2ced`
Grouped report: `Docs/researches/groups/group-003544-3d0d1f0c2ced_research.md`

## `sources/bpf-next/fs/btrfs/space-info.c`
Purpose: core Btrfs space-accounting and reclaim implementation. It owns reservation flow for metadata/data, ticket-based waiting, async/preemptive reclaim, chunk sizing, zoned reclaim paths, and periodic block-group reclaim decisions.

- Important symbols:
  `struct reserve_ticket` tracks blocked reservations (`bytes`, `error`, `steal`, waitqueue, lock).
  `calc_chunk_size()` / `calc_effective_data_chunk_size()` derive logical chunk sizes, with zoned mode forcing `zone_size`.
  `btrfs_init_space_info()`, `create_space_info()`, `init_space_info()` build `space_info` instances for SYSTEM/METADATA/DATA and optional zoned sub-groups.
  `reserve_bytes()` is the central allocator path; `btrfs_reserve_metadata_bytes()` and `btrfs_reserve_data_bytes()` are public wrappers.
  `btrfs_try_granting_tickets()` rechecks queued reservations when counters change.
  `flush_space()` is the reclaim state machine dispatcher across delayed items/refs, delalloc, chunk alloc, transaction commit, zone reset/reclaim.
  `do_async_reclaim_metadata_space()` / `do_async_reclaim_data_space()` implement normal async reclaim loops; `btrfs_preempt_reclaim_metadata_space()` does background pressure relief before hard ENOSPC.
  `calc_available_free_space()`, `check_can_overcommit()`, `btrfs_can_overcommit()` encode metadata overcommit policy.
  `do_reclaim_sweep()` and reclaim-threshold helpers drive periodic background block-group relocation.
- Dependencies visible here:
  relies on `btrfs_space_info` accounting API from `space-info.h`, transaction helpers, delayed inode/refs/data flushing, chunk allocator, block-group lists, zoned helpers, sysfs registration, and tracepoints.
- Integration role:
  this is the coordination layer between reservation callers, block reserves, chunk allocation, transaction lifecycle, reclaim workers, zoned-space reuse, and sysfs-visible allocation state.
- Risks:
  lock ordering is critical (`space_info->lock`, block-group locks, ticket locks, wait queues); bugs can leak `bytes_may_use` or strand tickets.
  Overcommit logic is metadata-only and intentionally pessimistic/heuristic; mixed/data cases bypass it.
  Reclaim behavior differs significantly in zoned mode (`RECLAIM_ZONES`, `RESET_ZONES`, subgroup handling).
  Ticket cancellation on signal must remove the ticket before reclaim grants it, otherwise accounting leaks occur.
- Study notes:
  the large header comment is the design map; read it first.
  Follow the counter transitions: `bytes_may_use -> bytes_reserved -> bytes_used`.
  The reclaim loops advance by `enum btrfs_flush_state` ordering from the header and reset when `tickets_id` changes, which is the file’s notion of “progress”.
