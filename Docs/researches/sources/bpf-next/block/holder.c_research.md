# Research: sources/bpf-next/block/holder.c

Source group: `group-000966-d5e349ffd190`
Grouped report: `Docs/researches/groups/group-000966-d5e349ffd190_research.md`

## `sources/bpf-next/block/holder.c`
- Purpose: maintains sysfs holder/slave relationships between a holder disk and claimed underlying block devices.
- Important symbols: `bd_link_disk_holder()`, `bd_unlink_disk_holder()`, `bd_find_holder_disk()`, internal `struct bd_holder_disk`.
- Dependencies: uses `disk->slave_dir`, `bdev->bd_holder_dir`, `disk->slave_bdevs`, `disk->open_mutex`, and sysfs link helpers.
- Integration role: supports stacked block drivers such as DM by exposing `/sys/block/<holder>/slaves/*` and `/sys/block/<slave>/holders/*`.
- Risks/study notes: lifetime handling is manual via `kobject_get/put` because `del_gendisk()` drops the initial holder-dir ref; reference counting is per holder/slave pair; caller must already have claimed the slave device.
