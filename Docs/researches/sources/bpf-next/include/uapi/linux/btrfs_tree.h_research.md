# Research: sources/bpf-next/include/uapi/linux/btrfs_tree.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/btrfs_tree.h`
Defines the on-disk Btrfs tree and superblock format that userspace search/debug/recovery tools may need to parse. Important content includes object IDs, key/item type constants, packed disk structs (`btrfs_super_block`, `btrfs_header`, `btrfs_root_item`, `btrfs_inode_item`, `btrfs_chunk`, etc.), checksum/profile/flag enums, and helper inlines like `btrfs_dir_flags_to_ftype`, `chunk_to_extended`, `extended_to_chunk`, and `btrfs_qgroup_level`. It depends on `linux/btrfs.h`, `linux/types.h`, and `stddef.h`; integration is tight with the ioctl search API and any binary tooling that reads raw metadata or validates disk images. Main risks are endianness (`__le*` everywhere), packed-struct layout, obsolete-but-retained constants, and the need to distinguish UAPI exposure from actual mount/write authority; this file is a schema, not a full validator.
