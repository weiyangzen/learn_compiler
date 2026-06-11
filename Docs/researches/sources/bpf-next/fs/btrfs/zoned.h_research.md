# Research: sources/bpf-next/fs/btrfs/zoned.h

Source group: `group-003550-f6aaa663d37b`
Grouped report: `Docs/researches/groups/group-003550-f6aaa663d37b_research.md`

## `sources/bpf-next/fs/btrfs/zoned.h`
- Purpose: public zoned-mode API and helper layer, with full implementations declared under `CONFIG_BLK_DEV_ZONED` and no-op / fallback stubs otherwise.
- Important symbols: `struct btrfs_zoned_device_info` (zone size/count, active-zone accounting, bitmaps, cached superblock zones); exported zoned operations such as `btrfs_get_dev_zone_info`, `btrfs_load_block_group_zone_info`, `btrfs_zone_activate`, `btrfs_zone_finish`, `btrfs_reset_unused_block_groups`, and `btrfs_show_zoned_stats`.
- Inline helpers: `btrfs_dev_is_sequential`, `btrfs_dev_is_empty_zone`, empty-zone bit setters, device/superblock zone-type checks, zone-reset eligibility checks, zoned metadata/data-reloc lock wrappers, and `btrfs_zoned_bg_is_full`.
- Dependencies: block/zoned headers plus Btrfs device, block-group, inode, and disk-io headers.
- Integration role: central abstraction boundary for the rest of Btrfs. Callers can compile against a uniform API while zoned support is either real or stubbed out based on kernel config.
- Risks/study notes: dual-mode behavior is important. In non-zoned builds, many helpers silently succeed or return default values, so callers must rely on `btrfs_is_zoned()`/feature flags for meaning. The bitmap-based helpers assume `device->zone_info` is initialized and geometry-consistent.
