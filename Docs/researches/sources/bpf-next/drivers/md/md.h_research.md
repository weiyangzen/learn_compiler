# Research: sources/bpf-next/drivers/md/md.h

Source group: `group-002094-56294a2dd057`
Grouped report: `Docs/researches/groups/group-002094-56294a2dd057_research.md`

## `sources/bpf-next/drivers/md/md.h`
- Purpose: central internal header for Linux MD/RAID. It defines the core in-memory state for arrays (`struct mddev`), member devices (`struct md_rdev`), personalities (`struct md_personality`), sync threads, sysfs glue, and many helper APIs/macros shared across MD implementations.
- Important symbols/configuration: `enum sync_action`, `enum mddev_flags`, `enum recovery_flags`, `enum flag_bits`, `struct md_rdev`, `struct mddev`, `struct md_personality`, `struct md_thread`, and helpers like `reshape_interrupted()`, `mddev_lock()`, `rdev_blocked()`, `mddev_is_clustered()`. `MD_FAILFAST`, `MaxSector`, and `NR_RAID_BIOS` are global policy constants.
- Dependencies: heavy kernel block layer integration (`blkdev`, `bio`, `gendisk`, queue limits, block tracepoints), badblocks tracking, sysfs/kobject/kernfs, workqueues, timers, and MD userspace ABI constants from `md_u.h`.
- Integration role: this is the contract boundary between generic MD core and RAID personalities/bitmap/cluster submodules. Function pointers in `struct md_personality` let raid1/raid5/etc plug into common lifecycle, error handling, sync, reshape, and request routing.
- Risks: many state bits are interdependent rather than strongly typed; correctness depends on lock ordering (`reconfig_mutex`, `open_mutex`, `lock`) and atomic/bitflag conventions. Inline helpers like `sysfs_link_rdev()` and `mddev_check_write_zeroes()` assume object lifetime and queue availability are already valid.
- Study notes: follow `mddev->recovery`, `last_sync_action`, and `reshape_position` together; those encode most sync/reshape state. `md_rdev.flags` and `mddev.flags` are separate domains. `mddev_suspend_and_lock*()` wrappers show the expected suspend/reconfig sequencing.
