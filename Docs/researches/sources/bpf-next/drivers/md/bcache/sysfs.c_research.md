# Research: sources/bpf-next/drivers/md/bcache/sysfs.c

Source group: `group-002075-79ae73c0b5fe`
Grouped report: `Docs/researches/groups/group-002075-79ae73c0b5fe_research.md`

## `sources/bpf-next/drivers/md/bcache/sysfs.c`
- Purpose: Implements sysfs read/write interfaces for cached devices, flash-only volumes, cache sets, internal cache-set diagnostics, and cache devices.
- Important symbols/configuration: Static string tables define user-visible enums such as `bch_cache_modes`, `bch_stop_on_failure_modes`, `cache_replacement_policies`, and `error_actions`. `SHOW/STORE` handlers map attributes to fields and control paths. Attribute arrays plus `ATTRIBUTE_GROUPS()` and `KTYPE()` define the exported sysfs ABI.
- Dependencies/integration: Relies on `sysfs.h` macros for boilerplate and type-safe formatting/parsing, on `writeback.h` for writeback knobs, and on core lifecycle helpers from `super.c` such as `bch_cached_dev_attach()`, `bch_cache_set_stop()`, `bcache_write_super()`, `bch_uuid_write()`, and `bch_flash_dev_create()`.
- Risks: Many stores directly mutate live runtime state and sometimes persistent metadata in the same path, e.g. label changes update both backing-device superblock and cache-set UUID table. Locking is split between `STORE_LOCKED` wrappers and extra logic after `__cached_dev_store()`, so race review should focus on writeback thread state, delayed work scheduling, and detach/stop interactions.
- Study notes: Treat this file as the operational control surface. The largest semantic areas are cached-device writeback tuning, cache-set error/gc controls, and cache replacement policy selection. Internal-vs-public cache-set kobjects are separate sysfs groupings backed by the same show/store logic.
