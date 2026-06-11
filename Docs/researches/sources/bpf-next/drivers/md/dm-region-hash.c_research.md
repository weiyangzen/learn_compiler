# Research: sources/bpf-next/drivers/md/dm-region-hash.c

Source group: `group-002081-1d590928dffd`
Grouped report: `Docs/researches/groups/group-002081-1d590928dffd_research.md`

## `sources/bpf-next/drivers/md/dm-region-hash.c`
- Purpose: generic region-state tracker used by mirrored targets to coordinate dirty/clean/nosync/recovering state, delayed bios, and bounded parallel recovery.
- Important symbols: `struct dm_region_hash` holds the persistent dirty log, hash buckets, region lists (`clean_regions`, `quiesced_regions`, `recovered_regions`, `failed_recovered_regions`), recovery semaphore, and callbacks back into the owner target. `struct dm_region` tracks per-region state, pending count, and delayed bios. Core APIs include `dm_rh_inc_pending()`, `dm_rh_dec()`, `dm_rh_recovery_prepare/start/end()`, `dm_rh_mark_nosync()`, and `dm_rh_update_states()`.
- Dependencies: DM dirty-log interface, Linux lists/locks/mempools/vmalloc, and caller-supplied callbacks for dispatching delayed bios and waking workers.
- Integration role: this is the state machine that lets `dm-raid1` and similar code separate I/O handling from sync bookkeeping. It decides when a region can be marked clean, when writes must be delayed, and when recovery work can start.
- Risks: concurrency is intricate: hash-table membership is protected by `hash_lock`, while region state/list membership uses `region_lock`. `flush_failure` globally forces later regions to remain `NOSYNC` until resync. Allocation can fall back to `GFP_NOIO | __GFP_NOFAIL`, so memory pressure behavior is intentionally aggressive.
- Study notes: the most important invariants are that clean regions may be dropped from the hash, `pending == 0` is the gate for quiescing/cleaning, and delayed bios are replayed only after recovery completion via `complete_resync_work()`.
