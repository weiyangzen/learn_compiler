# Research: sources/bpf-next/drivers/md/bcache/super.c

Source group: `group-002075-79ae73c0b5fe`
Grouped report: `Docs/researches/groups/group-002075-79ae73c0b5fe_research.md`

## `sources/bpf-next/drivers/md/bcache/super.c`
- Purpose: Core bcache lifecycle and metadata path. It validates and reads on-disk superblocks, writes updated superblocks/UUID/priority metadata, creates and tears down cache sets and backing/flash devices, exposes global registration entry points, and coordinates shutdown/reboot behavior.
- Important symbols/configuration: `bcache_magic` and `invalid_uuid` define disk-format sentinels; `get_bucket_size()`, `read_super_common()`, and `read_super()` enforce superblock invariants across versioned formats and feature bits; `__write_super()`, `bch_write_bdev_super()`, and `bcache_write_super()` serialize metadata writes via closures and per-object semaphores; UUID persistence is centered on `uuid_io()`, `uuid_read()`, `__uuid_write()`; priority/generation persistence is centered on `prio_io()`, `bch_prio_write()`, `prio_read()`.
- Dependencies/integration: Pulls heavily on bcache internals from `bcache.h`, `btree.h`, `request.h`, `writeback.h`, `features.h`; integrates with block-layer bios, folios, gendisks, sysfs links, kthreads, workqueues, reboot notifier, and global device registration. `register_bcache()` is the external sysfs-driven ingestion path for both cache devices and backing devices.
- Risks: Many state transitions are lock/closure sensitive (`bch_register_lock`, per-superblock semaphores, attachment flags). Error paths mix async teardown, `kobject_put()`, `folio_put()`, and `fput()`, so lifetime bugs are a key review area. Superblock version/feature handling is compatibility-critical, especially around large-bucket feature variants and read-only fallback.
- Study notes: Follow flows separately: registration (`register_bcache()` -> `register_bdev()` / `register_cache()`), cache-set startup (`run_cache_set()`), and teardown (`bch_cache_set_stop()` / `bcache_device_stop()`). The reboot path is notable because it deliberately stops devices without holding `bch_register_lock` to avoid deadlock.
