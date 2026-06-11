# Research: sources/bpf-next/drivers/md/dm.h

Source group: `group-002092-d3e262c5b63d`
Grouped report: `Docs/researches/groups/group-002092-d3e262c5b63d_research.md`

## `sources/bpf-next/drivers/md/dm.h`
- Purpose: internal DM header exposing table, mapped-device, suspend, zoned, mempool, sysfs, and helper APIs to the DM subsystem.
- Important symbols/configuration:
  - Suspend/status flags: `DM_SUSPEND_LOCKFS_FLAG`, `DM_SUSPEND_NOFLUSH_FLAG`, `DM_STATUS_NOFLUSH_FLAG`.
  - `struct dm_dev_internal` wraps `dm_dev` with list/refcount for table device tracking.
  - Table-facing APIs: `dm_table_find_target()`, `dm_calculate_queue_limits()`, `dm_table_set_restrictions()`, suspend/resume target callbacks, immutable-target accessors, queue mode helpers.
  - Zoned APIs:
    - `dm_set_zones_restrictions()`
    - `dm_revalidate_zones()`
    - `dm_finalize_zone_settings()`
    - `dm_zone_endio()`
    - under `CONFIG_BLK_DEV_ZONED`, `dm_blk_report_zones()`, `dm_is_zone_write()`, `dm_zone_get_reset_bitmap()`, `dm_has_zone_plugs()`
  - Lifecycle and control APIs for mapped devices, internal suspend/resume, and table-device references.
  - Hash-lock helpers: `dm_num_hash_locks()` and `dm_hash_locks_index()`.
- Dependencies/configuration:
  - Includes public DM headers and internal stats support.
  - Several declarations are conditionally stubbed when zoned support is disabled.
- Integration role:
  - Serves as the internal contract between DM core and helpers/targets.
  - The zoned section is the key bridge for this repository subset.
- Risks:
  - The zoned stubs under `#else` mean callers must tolerate both compiled-in and compiled-out zoned support.
  - Many declarations assume callers respect locking and lifetime rules that are not restated here.
- Study notes:
  - Use this header to map exported symbols back into `dm.c` and `dm-zone.c`.
  - The presence of zoned helpers in generic DM headers shows zoned support is integrated into the core, not purely target-local.
