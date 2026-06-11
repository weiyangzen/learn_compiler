# Research: sources/bpf-next/drivers/md/dm-sysfs.c

Source group: `group-002082-3a4c0c2c6b99`
Grouped report: `Docs/researches/groups/group-002082-3a4c0c2c6b99_research.md`

## `sources/bpf-next/drivers/md/dm-sysfs.c`
- Purpose: sysfs bridge for mapped-device attributes under a `dm` kobject beneath the disk device.
- Important symbols: `struct dm_sysfs_attr` wraps generic `attribute` with DM-aware show/store callbacks. Static attributes are `name`, `uuid`, `suspended`, `use_blk_mq`, and `rq_based_seq_io_merge_deadline`.
- Behavior: generic `dm_attr_show()`/`dm_attr_store()` resolve `mapped_device` from `kobject`, invoke per-attribute handlers, and balance `dm_get`/`dm_put`.
- Integration role: `use_blk_mq` is compatibility-only and always reports `true`; `rq_based_seq_io_merge_deadline` is wired to deprecated handlers declared in `dm-rq.h`.
- Lifecycle: `dm_sysfs_init()` creates the kobject under `disk_to_dev(dm_disk(md))`; `dm_sysfs_exit()` drops it and waits for completion from the DM kobject release path.
- Risks/study notes: name/uuid helpers append `\n` via `strcat`, so they assume `dm_copy_name_and_uuid()` writes NUL-terminated strings into the provided buffer.
