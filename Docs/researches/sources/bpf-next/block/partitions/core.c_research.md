# Research: sources/bpf-next/block/partitions/core.c

Source group: `group-000966-d5e349ffd190`
Grouped report: `Docs/researches/groups/group-000966-d5e349ffd190_research.md`

## `sources/bpf-next/block/partitions/core.c`
- Purpose: central partition scanning, parser dispatch, partition device creation/removal, and partition sysfs/uevent plumbing.
- Important symbols: `check_part[]`, `check_partition()`, `blk_add_partitions()`, `bdev_disk_changed()`, `add_partition()`, `drop_partition()`, `bdev_add/del/resize_partition()`, `read_part_sector()`, `part_type`.
- Probe ordering: hard-coded parser precedence matters, especially for overlapping legacy formats and for GPT/LDM before MSDOS.
- Dependencies: xarray-backed `disk->part_tbl`, block device allocation, sysfs device model, md autodetect, page-cache folio reads, queue/capacity helpers.
- Integration role: converts parser results into live `struct block_device` partition children with dev_t allocation, metadata propagation, uevents, and holder directories.
- Risks/study notes: native-capacity unlock retry path can rescan; partitions beyond EOD are clamped or retried depending on driver support; adding partitions on host-managed zoned devices is rejected; partition overlap checks are enforced for runtime add/resize ioctls.
