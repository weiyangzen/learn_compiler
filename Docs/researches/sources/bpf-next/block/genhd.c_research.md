# Research: sources/bpf-next/block/genhd.c

Source group: `group-000966-d5e349ffd190`
Grouped report: `Docs/researches/groups/group-000966-d5e349ffd190_research.md`

## `sources/bpf-next/block/genhd.c`
- Purpose: manages `gendisk` lifecycle, disk numbering, sysfs/procfs exposure, stats aggregation, partition rescans, and teardown.
- Important symbols: `set_capacity*()`, `__register_blkdev()/unregister_blkdev()`, `disk_scan_partitions()`, `device_add_disk()/add_disk_fwnode()`, `del_gendisk()`, `invalidate_disk()`, `__alloc_disk_node()`, `__blk_alloc_disk()`, `put_disk()`, `set_disk_ro()`, `inc_diskseq()`.
- Configuration: legacy module autoload hooks are behind `CONFIG_BLOCK_LEGACY_AUTOLOAD`; `/proc/diskstats` and `/proc/partitions` are under `CONFIG_PROC_FS`; extra sysfs groups depend on integrity and tracing configs.
- Dependencies: device core, runtime PM, BDI registration, queue registration, blk-mq locking, partition xarray `part_tbl`, rq-qos, throttling, trace/integrity subsystems.
- Integration role: central registration path from low-level drivers into the block subsystem; creates `disk_type`/`block_class` devices, emits uevents, and wires queue ownership/refcount semantics.
- Risks/study notes: add/remove ordering is subtle around queue drain/freeze, sysfs links, and partition dropping; hidden disks suppress user-visible device nodes; dynamic majors/minors must be freed on all error paths; stats are summed per-CPU and can transiently race.
