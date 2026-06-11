# Research: sources/bpf-next/include/linux/fs/super_types.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fs/super_types.h`
Purpose: defines the core superblock data model, freeze ownership model, VFS superblock ops, and public/internal `SB_*` flags.
Key symbols/config: freeze state enums `SB_UNFROZEN..SB_FREEZE_COMPLETE`, `struct sb_writers`, `enum freeze_holder`, `struct super_operations`, and the large `struct super_block` with optional `CONFIG_SECURITY`, `CONFIG_FS_ENCRYPTION`, `CONFIG_FS_VERITY`, `CONFIG_UNICODE`, `CONFIG_FSNOTIFY` fields.
Dependencies/integration: central ABI-like header for VFS and filesystems; `super.h`, fsnotify, fscrypt, quota, export, writeback, and mount code all hang off these fields and callbacks.
Risks/study notes: layout is randomized via `__randomize_layout`, so consumers must use field names only. Several comments document VFS-only fields and cache-locality assumptions; `s_writers`/freeze counts and `s_iflags` bits are especially important when tracing mount/freeze behavior.
