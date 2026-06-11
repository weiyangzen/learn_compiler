# Research: sources/bpf-next/drivers/md/dm-cache-target.c

Source group: `group-002077-ea39303db7b1`
Grouped report: `Docs/researches/groups/group-002077-ea39303db7b1_research.md`

## `sources/bpf-next/drivers/md/dm-cache-target.c`
Purpose: device-mapper `cache` target implementation. It maps I/O between `origin_dev` and `cache_dev`, tracks dirty/discard state, coordinates promotions/demotions/writeback, persists metadata through `dm-cache-metadata`, and exposes constructor/status/message hooks via `cache_target`.

Important symbols/configuration:
- `struct cache` is the runtime state: devices, geometry (`sectors_per_block`, `origin_blocks`, `cache_size`), metadata handle `cmd`, policy, dirty/discard/invalid bitsets, migration counters, workqueue items, `dm_bio_prison_v2`, `dm_io_tracker`, and `batcher committer`.
- Modes split into metadata mode (`CM_WRITE`, `CM_READ_ONLY`, `CM_FAIL`) and I/O mode (`CM_IO_WRITEBACK`, `CM_IO_WRITETHROUGH`, `CM_IO_PASSTHROUGH`), configured by parsed feature args like `writeback`, `writethrough`, `passthrough`, `metadata2`, `no_discard_passdown`.
- `struct batcher` batches commit-dependent continuations and bios; `commit_op()` wraps `dm_cache_commit()`.
- Migration flow centers on `struct dm_cache_migration` and staged workers `mg_lock_writes() -> mg_copy()/overwrite() -> mg_upgrade_lock() -> mg_update_metadata() -> mg_complete()`.
- Core tunable: `migration_threshold` with default `2048`; periodic commit via `COMMIT_PERIOD`.

Dependencies:
- DM internals: `dm.h`, `dm_bio_prison_v2`, `dm-cache-metadata`, `dm-io-tracker`, `dm-cache-background-tracker`.
- Copy engine: `dm_kcopyd`.
- Policy API: `policy_lookup*`, `policy_get_background_work`, `policy_*dirty`, `policy_emit_config_values`, etc.
- Kernel workqueues, bitsets, bioset, mempool, rwsems, atomic counters.

Integration role:
- Constructor path `cache_ctr() -> parse_cache_args() -> cache_create()` wires metadata/cache/origin devices, opens metadata, creates policy/workqueue/prison/copy client, and installs DM target methods.
- Fast path `cache_map()` handles remap/deferral for normal I/O, discard, and flush; `cache_end_io()` releases prison locks and I/O accounting.
- Resume/suspend path persists dirty/discard/hints (`sync_metadata()`), reloads mappings/discards (`cache_preresume()`), and drives periodic worker activity (`do_waker`, `check_migrations`).
- Message/status interfaces support runtime config and passthrough invalidation (`invalidate_cblocks`).

Risks:
- Concurrency is dense: prison locks, `background_work_lock`, batcher state, and bitset updates are spread across request and worker context; regressions here are likely subtle.
- `continue_after_commit()` / `issue_after_commit()` appear to queue work when `commit_scheduled` is already true, which is counterintuitive and worth checking against expected batcher semantics.
- Metadata failures degrade mode and abort transactions; many callers continue in reduced mode, so error-path testing matters.
- Dirty/discard state is mirrored across in-memory bitsets, policy state, and on-disk metadata; sync bugs can corrupt cache semantics after crash/reload.

Study notes:
- Read this with the lifecycle split in mind: constructor/resume, bio mapping, migration/invalidation workers, metadata sync, teardown.
- The key correctness boundary is “data move completed and quiesced” before metadata update/commit.
- `passthrough` mode is not just a routing switch; writes invalidate cached mappings.
