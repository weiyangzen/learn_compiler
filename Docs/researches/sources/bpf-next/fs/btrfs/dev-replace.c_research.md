# Research: sources/bpf-next/fs/btrfs/dev-replace.c

Source group: `group-003532-7bd9285d6299`
Grouped report: `Docs/researches/groups/group-003532-7bd9285d6299_research.md`

## `sources/bpf-next/fs/btrfs/dev-replace.c`
- Purpose: implements online device replacement. It coordinates persistent replace state, target device initialization, copy-via-scrub, write duplication, final device swap, cancel/suspend/resume, and zoned block-group copy markers.
- Important symbols: startup/state load `btrfs_init_dev_replace()`, target setup `btrfs_init_dev_replace_tgtdev()`, persistent item flush `btrfs_run_dev_replace()`, replace control `btrfs_dev_replace_start()`, `btrfs_dev_replace_cancel()`, `btrfs_resume_dev_replace_async()`, worker `btrfs_dev_replace_kthread()`, and finishing logic `btrfs_dev_replace_finishing()`. `mark_block_group_to_copy()` / `btrfs_finish_block_group_to_copy()` are zoned-specific helpers; `btrfs_dev_replace_update_device_in_mapping_tree()` rewrites active chunk maps.
- Dependencies/integration/risks: depends on scrub, device list/mapping tree/chunk mutexes, transaction commits for persisted state, sysfs, zoned checks, and bio blocking through `bio_counter`. The highest-risk path is finishing: it commits outstanding IO, blocks bios, updates mapping tree/device IDs/UUIDs, and removes the source device under multiple locks. Error paths are intricate, especially when state exists on disk but source/target devices are missing or when scrub fails mid-operation.
