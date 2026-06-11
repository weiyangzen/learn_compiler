# Research: sources/bpf-next/drivers/md/dm-zone.c

Source group: `group-002092-d3e262c5b63d`
Grouped report: `Docs/researches/groups/group-002092-d3e262c5b63d_research.md`

## `sources/bpf-next/drivers/md/dm-zone.c`
- Purpose: device-mapper zoned-block helper layer. It bridges DM tables/targets with block-layer zone reporting, zone append capability decisions, queue limit derivation, zone revalidation, and zone-reset bitmap generation.
- Important symbols:
  - `dm_blk_do_report_zones()` walks DM targets from `args->next_sector`, calling each target’s `report_zones` op until enough zones are reported or disk capacity is reached.
  - `dm_blk_report_zones()` is the user-facing `gendisk->fops->report_zones` entry. It handles the special `zone_revalidate_map` path used during `__bind()` before the table is live.
  - `dm_report_zones_cb()` remaps `blk_zone.start/wp` from underlying-device coordinates into target/device-mapper coordinates and forwards to `disk_report_zone()`.
  - `dm_report_zones()` is the exported helper targets use to implement `target_type.report_zones`.
  - `dm_is_zone_write()` classifies DM bios that matter for zoned write ordering: regular writes and write-zeroes, excluding flush-only cases and zero-length bios.
  - `dm_revalidate_zones()` re-runs zone discovery while the mapped device is suspended and may initialize resources needed for zone-append emulation.
  - `dm_set_zones_restrictions()` derives queue limits such as `max_open_zones`, `max_active_zones`, and zone-append support by iterating target devices.
  - `dm_finalize_zone_settings()` flips `DMF_EMULATE_ZONE_APPEND` and clears `nr_zones` for non-zoned exposure.
  - `dm_zone_endio()` fixes the original bio sector after `REQ_OP_ZONE_APPEND`.
  - `dm_zone_get_reset_bitmap()` reports zones and marks those needing reset.
- Dependencies/configuration:
  - Uses DM core types from `dm-core.h` and block-layer zoned APIs such as `blkdev_report_zones()`, `blk_revalidate_disk_zones()`, `disk_report_zone()`, `blk_zone` state enums, and queue limit fields.
  - Depends on target callbacks: `report_zones`, `iterate_devices`, `emulate_zone_append`, and `zone_reset_all_supported`.
- Integration role:
  - Plugged into DM core via `dm_blk_report_zones()` and `dm_zone_endio()`; also used during queue-limit calculation and table binding.
  - Lets individual targets expose consistent zoned semantics without duplicating remap logic.
- Risks:
  - Revalidation is stateful: `zone_revalidate_map`/`revalidate_map_task` must only be used in the intended bind-time window.
  - Partial mapping of underlying sequential zones makes open/active zone limits unreliable; code warns but often cannot hard-fail.
  - Existing zone write plug resources prevent later table changes such as zone size changes or switching away from emulated append.
- Study notes:
  - Read alongside `dm.c` zoned paths: `dm_accept_partial_bio()`, `clone_endio()`, zone-reset-all emulation, and `zoned_enabled`.
  - Key design point: DM exposes zoned behavior at mapped-device level while translating all coordinates and capability checks across target boundaries.
