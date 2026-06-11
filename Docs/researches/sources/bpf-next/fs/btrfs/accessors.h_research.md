# Research: sources/bpf-next/fs/btrfs/accessors.h

Source group: `group-003528-9e763b4e4419`
Grouped report: `Docs/researches/groups/group-003528-9e763b4e4419_research.md`

## `sources/bpf-next/fs/btrfs/accessors.h`
- Purpose: large inline accessor layer for Btrfs tree/block/super/item structures, wrapping raw extent-buffer reads/writes and stack copies in consistent endian-aware helpers.
- Key symbols: macro families `read_eb_member`/`write_eb_member`, `BTRFS_SETGET_FUNCS`, `BTRFS_SETGET_HEADER_FUNCS`, `BTRFS_SETGET_STACK_FUNCS`; hundreds of generated accessors for `btrfs_dev_item`, `btrfs_chunk`, items, roots, superblocks, extents, qgroups, etc.; little-endian fast paths for `btrfs_disk_key_*` and key conversion helpers.
- Integration/risk notes: this is the shared ABI glue between in-memory code and `uapi/linux/btrfs_tree.h` layouts, so struct offsets and field sizes are invariants. Study the pointer-as-offset idiom (`btrfs_item_ptr`, `btrfs_node_key_ptr_offset`) and the few helpers with extra invariants such as `WARN_ON(!IS_ALIGNED(...))` in `btrfs_set_device_total_bytes`.
