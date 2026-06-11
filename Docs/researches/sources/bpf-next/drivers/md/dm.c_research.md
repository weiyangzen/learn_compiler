# Research: sources/bpf-next/drivers/md/dm.c

Source group: `group-002092-d3e262c5b63d`
Grouped report: `Docs/researches/groups/group-002092-d3e262c5b63d_research.md`

## `sources/bpf-next/drivers/md/dm.c`
- Purpose: core device-mapper implementation. In the visible subset it provides module init/exit, mapped-device allocation/lifecycle, table binding/swap, open/ioctl/dax operations, bio splitting/cloning/submission, suspend/resume, deferred I/O/requeue, zoned integration hooks, and persistent reservation forwarding.
- Important symbols/configuration:
  - Global/module state:
    - `_major`, `_minor_idr`, `deferred_remove_workqueue`, `dm_global_event_nr`.
    - static keys `stats_enabled`, `swap_bios_enabled`, `zoned_enabled`.
    - tunables `reserved_bio_based_ios`, `dm_numa_node`, `swap_bios`.
  - Bio/private-data plumbing:
    - `dm_per_bio_data()` and `dm_bio_from_per_bio_data()` map between DM’s front padding and bio-visible storage.
    - `struct clone_info`, `alloc_io()`, `alloc_tio()`, `clone_endio()` are core cloning/completion machinery.
  - Zoned integration:
    - `clone_endio()` calls `dm_zone_endio()` when zoned support is active and the underlying bdev is zoned.
    - `dm_accept_partial_bio()` explicitly forbids partial acceptance for zoned writes/zone mgmt bios when zoned behavior matters.
    - `dm_zone_bio_needs_split()`, `dm_zone_plug_bio()`, `__send_zone_reset_all()` implement DM-level zoned special handling, including emulation of `REQ_OP_ZONE_RESET_ALL`.
    - `dm_blk_dops.report_zones = dm_blk_report_zones`.
  - Submit path:
    - `dm_submit_bio()` gets live table or queues bio during suspend.
    - `dm_split_and_process_bio()` is the main split/dispatch engine, handling abnormal IO, preflush, polling, zone reset all, and recursion for remainder bios.
    - `__map_bio()` calls target `map()` and interprets `DM_MAPIO_*`.
  - Table/device lifecycle:
    - `alloc_dev()`, `cleanup_mapped_device()`, `free_dev()`, `dm_create()`, `dm_destroy()`.
    - `__bind()/__unbind()`, `dm_swap_table()`, `dm_setup_md_queue()`.
  - Suspend/resume:
    - `__dm_suspend()`, `dm_suspend()`, `__dm_resume()`, `dm_resume()`, plus internal suspend variants.
  - Device references and holders:
    - table-device caching via `open_table_device()`, `dm_get_table_device()`, `dm_put_table_device()`.
  - PR/ioctl:
    - `dm_prepare_ioctl()` routes to single-target `prepare_ioctl`.
    - Persistent reservation helpers iterate underlying devices or forward to one device as needed.
- Dependencies/configuration:
  - Pulls in `dm-core.h`, request-based support, uevent, IMA, DAX, blk-crypto, blk-zoned, and numerous block-layer helpers.
  - Uses compile-time zoned support via `CONFIG_BLK_DEV_ZONED`, but also runtime gating through `zoned_enabled`.
- Integration role:
  - This is the central execution framework that targets like `dm-zoned` plug into.
  - The zoned helper file and target-specific code depend on this file’s live-table access, bio cloning contracts, and completion behavior.
- Risks:
  - The submit/split/requeue/suspend state machine is intricate; small ordering mistakes can deadlock or break bio ownership.
  - Zoned behavior is layered into generic paths using static keys; mismatched queue limits/flags could let unsupported partial or reordered writes through.
  - `REQ_OP_ZONE_RESET_ALL` emulation may allocate and submit many bios; bitmap correctness from `dm-zone.c` is critical.
- Study notes:
  - For this subset, focus on `dm_split_and_process_bio()`, `clone_endio()`, suspend/resume paths, and the zoned-specific branches.
  - Read with `dm.h` for exported internal APIs and with `dm-zone.c`/`dm-zoned-target.c` for how targets consume these hooks.
