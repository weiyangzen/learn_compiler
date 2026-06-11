# Research: sources/bpf-next/block/blk-zoned.c

Source group: `group-000965-024a9e914a9c`
Grouped report: `Docs/researches/groups/group-000965-024a9e914a9c_research.md`

## `sources/bpf-next/block/blk-zoned.c`
- Implements zoned block-device support across three areas: zone reporting/management ioctls, cached zone-condition/write-pointer tracking, and zone write plugging for serialized sequential writes and zone-append emulation.
- The core structure is `struct blk_zone_wplug`, a per-zone plug with refcounting, BIO queue, work item, cached condition, and write-pointer offset. It is stored in a hashed per-disk table and serviced either by per-plug work or a per-disk worker thread.
- Important exported paths: `blkdev_report_zones()`, `blkdev_report_zones_cached()`, `blkdev_get_zone_info()`, `blkdev_zone_mgmt()`, `blk_revalidate_disk_zones()`, `blk_zone_issue_zeroout()`, and submission/completion helpers like `blk_zone_plug_bio()` and `blk_zone_write_plug_bio_endio()`.
- Dependencies are broad: `blk-mq`, request/BIO submission paths, queue limit fields (`chunk_sectors`, open/active zone limits), RCU, mempools, kthreads, tracepoints, and zoned-device driver callbacks (`report_zones`, `submit_bio`).
- Main risks are concurrency and state drift: refcount + RCU lifetime, lock ordering around plug mutation, stale write-pointer recovery via `BLK_ZONE_WPLUG_NEED_WP_UPDATE`, and explicit abort behavior when mixing native zone append with regular writes.
- Study notes: start with `blk_zone_plug_bio()` for the submission path, then `blk_zone_write_plug_finish_request()` / `blk_zone_write_plug_bio_endio()` for release of plugs, and finally `blk_revalidate_disk_zones()` for how the cache is initially built and refreshed.
