# Research: sources/bpf-next/block/blk-ia-ranges.c

Source group: `group-000962-535de80637da`
Grouped report: `Docs/researches/groups/group-000962-535de80637da_research.md`

## `sources/bpf-next/block/blk-ia-ranges.c`
- Purpose: manages "independent access ranges" metadata for a disk and publishes it in sysfs.
- Important symbols/config: sysfs ktypes for range set and individual entries, registration/unregistration helpers, validation/sorting logic (`disk_check_ia_ranges()`), change detection, public alloc/set APIs.
- Dependencies: `gendisk`, `request_queue->sysfs_lock`, kobject lifetime rules, disk capacity via `get_capacity()`.
- Integration role: lets drivers attach a partitioning of disk LBAs into concurrent-positioning ranges and exposes each range’s `sector`/`nr_sectors` as sysfs objects.
- Risks: validity rules are strict: ranges must be non-empty, fully cover capacity, have no holes, and end up sorted by starting sector. Registration failure paths carefully unwind partially-added kobjects.
- Study notes: the code mutates range order in place while validating; callers should treat the provided `iars` as owned/normalized by this layer after `disk_set_independent_access_ranges()`.
