# Research: sources/bpf-next/drivers/md/dm-clone-target.c

Source group: `group-002077-ea39303db7b1`
Grouped report: `Docs/researches/groups/group-002077-ea39303db7b1_research.md`

## `sources/bpf-next/drivers/md/dm-clone-target.c`
Purpose: device-mapper `clone` target. It presents a destination device that gradually hydrates from a read-only source device, routing reads/writes based on per-region hydration state and persisting progress through `dm-clone-metadata`.

Important symbols/configuration:
- `struct clone` stores metadata/source/dest devices, region geometry (`region_size`, `region_shift`, `nr_regions`), deferred bio lists, hydration thresholds/batch size, workqueue state, kcopyd client, and mode/flags.
- Feature flags: `DM_CLONE_DISCARD_PASSDOWN`, `DM_CLONE_HYDRATION_ENABLED`, `DM_CLONE_HYDRATION_SUSPENDED`.
- Metadata modes mirror cache target patterns: `CM_WRITE`, `CM_READ_ONLY`, `CM_FAIL`.
- Hydration tracking uses `struct dm_clone_region_hydration` plus a hash table (`HASH_TABLE_BITS = 15`) to serialize work per region and attach deferred bios.
- Runtime tunables: `hydration_threshold`, `hydration_batch_size`, plus messages `enable_hydration` / `disable_hydration`.

Dependencies:
- DM core/target APIs, `dm-clone-metadata`, `dm_kcopyd`, workqueues, mempool, bio utilities, block queue limits.
- Uses destination flushes (`blkdev_issue_flush`) to make metadata commits crash-safe.

Integration role:
- Constructor `clone_ctr()` parses devices/region/features/core args, opens metadata, allocates hydration structures, and registers flush/discard support.
- Fast path `clone_map()` routes:
  - hydrated regions -> destination,
  - unhydrated reads -> source,
  - unhydrated writes -> remap to destination and trigger hydration.
- Hydration completion updates metadata, wakes deferred bios, and may defer REQ_FUA completion until commit.
- Worker path batches normal deferred bios, deferred discards, deferred flush/FUA completion, metadata commits, and background hydration.

Risks:
- Hydration and I/O share state through per-bucket locks, target-wide bio lists, and atomic counters; suspension ordering relies on memory barriers (`smp_mb__after_atomic()`).
- `clone_endio()` only decrements `ios_in_flight`; worker wakeups after I/O quiescence depend on hydration callback and periodic waker, so starvation behavior is worth inspecting.
- Commit failure path forces read-only/fail mode and reloads the in-core bitset; writes arriving during or after degradation will change behavior sharply.
- Background batching logic (`__batch_hydration`, `hydration_copy`) assumes adjacent-region grouping and careful `hydrations_in_flight` accounting.

Study notes:
- The target’s correctness hinges on one invariant: a region is marked hydrated only after its destination contents are durable.
- Distinguish foreground hydration (write-triggered, possibly overwrite shortcut) from background hydration (copy idle regions in batches).
- Discard is treated as “fast hydration” by marking regions hydrated without copying.
