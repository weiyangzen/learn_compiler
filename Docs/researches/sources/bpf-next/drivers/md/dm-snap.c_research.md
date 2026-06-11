# Research: sources/bpf-next/drivers/md/dm-snap.c

Source group: `group-002082-3a4c0c2c6b99`
Grouped report: `Docs/researches/groups/group-002082-3a4c0c2c6b99_research.md`

## `sources/bpf-next/drivers/md/dm-snap.c`
- Purpose: core snapshot/origin/snapshot-merge target implementation, including exception tracking, COW orchestration, merge state machine, and registration of three DM target types.
- Important symbols: `struct dm_snapshot` is the main runtime state with origin/cow devices, exception tables (`pending`, `complete`), kcopyd client, merge flags, throttling state, and tracked-chunk hash for read/write conflict control. `struct dm_snap_pending_exception` tracks one in-flight exception and queued bios. `struct origin` / `struct dm_origin` index snapshots and origin targets globally.
- Mapping flow: `snapshot_map()` handles live snapshot I/O, remapping reads/writes via completed or pending exceptions, optimizing full-chunk writes with `start_full_bio()`, and optionally translating discard into zeroing or passdown. `origin_map()` is linear but triggers exception creation across attached snapshots via `do_origin()` / `__origin_write()`. `snapshot_merge_map()` combines snapshot semantics with merge-time deferral of overlapping writes.
- Exception lifecycle: pending exceptions are inserted in a hash table, allocated through store `prepare_exception()`, copied via kcopyd, then committed to metadata through `commit_exception()`. Completion ordering is serialized using `exception_sequence` and `out_of_order_tree`.
- Merge path: `start_merge()`/`stop_merge()` control the merge loop; `snapshot_merge_next_chunks()` asks the store for the next linear run, ensures other snapshots have reallocated overlapping chunks, waits for conflicting tracked I/O to drain, copies from COW back to origin, then `commit_merge()` and prunes in-memory exceptions.
- Configuration/dependencies: module param `snapshot_cow_threshold` bounds concurrent COW copies; uses `dm-kcopyd`, exception-store backends, target registration, global origin hash tables, and `ti->per_io_data_size` for tracked-chunk metadata.
- Risks: concurrency is the dominant complexity. Locks mix `_origins_lock`, per-snapshot `rwsem`, exception-table slot spinlocks, `tracked_chunk_lock`, and kcopyd callback single-thread assumptions. Snapshot handover between tables sharing a COW device is validation-heavy and easy to break. Merge correctness depends on reverse-order exception removal and queued-bio release timing.
- Study notes: this is the integration hub for persistent/transient stores and exposes three targets: `"snapshot-origin"`, `"snapshot"`, and `"snapshot-merge"`.
