# Research: sources/bpf-next/fs/zonefs/zonefs.h

Source group: `group-003709-5b9a51bf9b2c`
Grouped report: `Docs/researches/groups/group-003709-5b9a51bf9b2c_research.md`

## `sources/bpf-next/fs/zonefs/zonefs.h`
- Purpose: primary internal header for zonefs types, on-disk superblock layout, flags, mount options, and exported helpers.
- Important symbols: `struct zonefs_zone`, `struct zonefs_zone_group`, `struct zonefs_inode_info`, `struct zonefs_super`, feature bits `ZONEFS_F_*`, mount flags `ZONEFS_MNTOPT_*`, `struct zonefs_sb_info`, inline helpers for inode/zone type tests, and public function declarations.
- Dependencies/config: depends on VFS core types, uuid, mutex/kobject infrastructure, and zoned block enums.
- Integration role: defines both the in-memory object model and the on-disk superblock ABI for zonefs.
- Risks: comments around mount-option meanings show naming/comment drift (`ERRORS_RO/ZRO/ZOL/REPAIR` comments are easy to misread); `ZONEFS_ZONE_CNV` uses high bit tagging in `z_flags`; `s_reserved[3988]` size is ABI-sensitive and checked in module init.
- Study notes: this header is sufficient to understand most zonefs state machines before reading implementation files.
