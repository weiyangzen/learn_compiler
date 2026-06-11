# Research: sources/bpf-next/drivers/md/dm-zoned-reclaim.c

Source group: `group-002092-d3e262c5b63d`
Grouped report: `Docs/researches/groups/group-002092-d3e262c5b63d_research.md`

## `sources/bpf-next/drivers/md/dm-zoned-reclaim.c`
- Purpose: background reclaim engine for `dm-zoned`. It reclaims random/cache/buffered zones by copying valid blocks, remapping chunks, freeing empty zones, and pacing itself based on workload idleness and free-zone pressure.
- Important symbols/configuration:
  - `struct dmz_reclaim` holds metadata pointer, delayed workqueue state, `dm_kcopyd` client/throttle, per-device index, activity timestamp, and copy status flags.
  - Thresholds:
    - `DMZ_IDLE_PERIOD = 10 * HZ`
    - `DMZ_RECLAIM_LOW_UNMAP_ZONES = 30`
    - `DMZ_RECLAIM_HIGH_UNMAP_ZONES = 50`
  - Copying:
    - `dmz_reclaim_copy()` scans valid extents from source zone bitmaps and copies them via `dm_kcopyd_copy()`.
    - `dmz_reclaim_align_wp()` zero-fills holes before writing into sequential destination zones to preserve sequential write rules.
  - Reclaim modes:
    - `dmz_reclaim_buf()` merges a buffer zone back into its sequential data zone.
    - `dmz_reclaim_seq_data()` migrates sequential data into its buffer zone and remaps the chunk there.
    - `dmz_reclaim_rnd_data()` migrates random/cache data into a free sequential or fallback random zone.
    - `dmz_reclaim_empty()` fast-frees empty mapped zones.
  - Scheduling:
    - `dmz_reclaim_percentage()` computes free random/cache percentage.
    - `dmz_should_reclaim()` starts reclaim when idle or under pressure, but skips reclaim on device 0 in multi-device cache-only setups.
    - `dmz_reclaim_work()` sets `dm_kcopyd` throttle and runs one reclaim cycle, then reschedules if needed.
- Dependencies/configuration:
  - Depends on metadata alloc/free/map/bitmap APIs from `dm-zoned-metadata.c`, zone helpers from `dm-zoned.h`, and `dm_kcopyd`.
  - Uses per-zone terminate/reclaim flags to coordinate with foreground I/O.
- Integration role:
  - Each `dmz_dev` gets a reclaim worker from `dmz_ctr_reclaim()` in target construction.
  - Foreground I/O updates access time through `dmz_reclaim_bio_acc()`; metadata allocator may proactively schedule reclaim when free zones drop.
- Risks:
  - Reclaim correctness hinges on metadata flush after remap/invalidate operations; `dmz_do_reclaim()` explicitly flushes metadata after each success.
  - Interrupting reclaim (`DMZ_RECLAIM_TERMINATE`) must avoid leaving chunk mappings half-transitioned.
  - Sequential destination writes must remain ordered; `dmz_reclaim_align_wp()` zeroout behavior is essential.
- Study notes:
  - The reclaim policy is pressure-and-idleness based, not a full garbage-collection scheduler.
  - Focus on the three reclaim transformations; they define how dm-zoned converts scarce random-write capacity back into reusable space.
