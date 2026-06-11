# Research: sources/bpf-next/drivers/md/dm-raid1.c

Source group: `group-002081-1d590928dffd`
Grouped report: `Docs/researches/groups/group-002081-1d590928dffd_research.md`

## `sources/bpf-next/drivers/md/dm-raid1.c`
- Purpose: DM “mirror” target implementation built around region-based dirty logging, async read balancing, mirrored writes, and background recovery/resynchronization.
- Important symbols: `struct mirror_set` owns bio queues, dirty-region hash `rh`, `dm_kcopyd`/`dm_io` clients, recovery workers, mirror list, and feature flags (`DM_RAID1_HANDLE_ERRORS`, `DM_RAID1_KEEP_LOG`). `mirror_ctr()` parses dirty-log config, mirror legs, and optional features; `mirror_map()` routes reads directly when safe and queues writes; `do_mirror()` is the main worker draining queued reads/writes/failures and driving recovery.
- Dependencies: DM target APIs, dirty-log subsystem, region hash, kcopyd, dm-io, workqueues/timers, and block-layer bio helpers.
- Integration role: provides classic mirrored-block semantics above multiple component devices, using the region hash and dirty log to track sync state and drive recovery.
- Risks: error handling mode materially changes semantics. Without `handle_errors`, some failures are tolerated more optimistically; with `keep_log`, failed writes can hold or fail I/O instead of pretending success. Recovery, suspend, and delayed I/O interact tightly, so ordering bugs here would be high impact.
- Study notes: understand the three write-region states (`CLEAN`, `DIRTY`, `NOSYNC`/recovering) together with `dm_region_hash`. Read retry behavior depends on `dm_bio_record` state being available from per-bio data.
